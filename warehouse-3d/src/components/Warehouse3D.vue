<template>
  <div class="warehouse-container">
    <div ref="container" class="canvas-container"></div>

    <!-- 物料属性弹窗 -->
    <div v-if="selectedCargo" class="cargo-modal" :style="modalStyle">
      <div class="modal-header">
        <h3>物料信息</h3>
        <button class="close-btn" @click="closeModal">&times;</button>
      </div>
      <div class="modal-body">
        <div class="info-row">
          <span class="label">物料编号:</span>
          <span class="value">{{ selectedCargo.id }}</span>
        </div>
        <div class="info-row">
          <span class="label">物料名称:</span>
          <span class="value">{{ selectedCargo.name }}</span>
        </div>
        <div class="info-row">
          <span class="label">规格:</span>
          <span class="value">{{ selectedCargo.spec }}</span>
        </div>
        <div class="info-row">
          <span class="label">型号:</span>
          <span class="value">{{ selectedCargo.model }}</span>
        </div>
        <div class="info-row">
          <span class="label">数量:</span>
          <span class="value">{{ selectedCargo.quantity }} 件</span>
        </div>
        <div class="info-row">
          <span class="label">位置:</span>
          <span class="value">{{ selectedCargo.position }}</span>
        </div>
        <div class="info-row">
          <span class="label">入库时间:</span>
          <span class="value">{{ selectedCargo.inboundDate }}</span>
        </div>
      </div>
    </div>

    <!-- 控制面板 -->
    <div class="control-panel">
      <h4>仓库统计</h4>
      <p>总货位: {{ totalSlots }}</p>
      <p>已存放: {{ cargoCount }}</p>
      <p>利用率: {{ utilizationRate }}%</p>

      <!-- 排切换 -->
      <div class="row-toggle">
        <label>显示货架排</label>
        <div class="toggle-buttons">
          <button
            v-for="r in ROWS"
            :key="r"
            :class="{ active: visibleRows.includes(r - 1) }"
            @click="toggleRow(r - 1)"
          >
            {{ r }}排
          </button>
        </div>
        <button class="show-all-btn" @click="showAllRows">显示全部</button>
      </div>

      <!-- 位置定位 -->
      <div class="location-input">
        <label>位置定位 (排-列-层)</label>
        <div class="input-group">
          <input
            v-model="locationInput"
            type="text"
            placeholder="如: 2-20-10"
            @keyup.enter="navigateToLocation"
          />
          <button @click="navigateToLocation">定位</button>
        </div>
        <p class="input-hint">范围: 1-{{ROWS}}排, 1-{{COLS}}列, 1-{{LAYERS}}层</p>
      </div>

      <div class="btn-group">
        <button @click="resetCamera">重置视角</button>
        <button @click="regenerateCargo">重新生成货物</button>
      </div>
    </div>

    <!-- 提示信息 -->
    <div class="tips">
      <p>鼠标左键: 旋转视角 | 鼠标右键: 平移 | 滚轮: 缩放 | 点击货物: 查看详情</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

// 仓库配置
const ROWS = 4      // 排
const COLS = 40     // 列
const LAYERS = 20   // 层

// 货架尺寸配置
const SHELF_UNIT_SIZE = 2  // 每个货位单元大小
const SHELF_HEIGHT = 2.5   // 每层高度
const AISLE_WIDTH = 3     // 通道宽度

// 响应式数据
const container = ref(null)
const selectedCargo = ref(null)
const modalStyle = ref({})
const cargoData = ref([])
const locationInput = ref('')  // 位置定位输入
const visibleRows = ref([...Array(ROWS).keys()])  // 可见的排（默认全部显示）

// 计算属性
const totalSlots = computed(() => ROWS * COLS * LAYERS)
const cargoCount = computed(() => cargoData.value.length)
const utilizationRate = computed(() => ((cargoCount.value / totalSlots.value) * 100).toFixed(1))

// Three.js 相关变量
let scene, camera, renderer, controls
let cargoMeshes = []
let shelfGroups = []  // 存储每排货架的组
let labelSprites = []  // 存储标签精灵
const raycaster = new THREE.Raycaster()
const mouse = new THREE.Vector2()

// 物料名称列表
const cargoNames = [
  '电子元件', '机械零件', '化工原料', '食品包装', '医疗器械',
  '纺织原料', '五金配件', '塑料粒子', '金属板材', '橡胶制品',
  '陶瓷制品', '玻璃器皿', '纸制品', '木制品', '建材'
]

// 规格列表
const specs = ['100x100x100mm', '200x150x100mm', '300x200x150mm', '400x300x200mm', '500x400x300mm']

// 型号列表
const models = ['A-100', 'B-200', 'C-300', 'D-400', 'E-500', 'F-600', 'G-700', 'H-800']

// 生成随机货物数据
function generateCargoData(count) {
  const data = []
  const usedPositions = new Set()

  while (data.length < count) {
    const row = Math.floor(Math.random() * ROWS)
    const col = Math.floor(Math.random() * COLS)
    const layer = Math.floor(Math.random() * LAYERS)
    const posKey = `${row}-${col}-${layer}`

    if (!usedPositions.has(posKey)) {
      usedPositions.add(posKey)
      data.push({
        id: `WL${String(data.length + 1).padStart(6, '0')}`,
        name: cargoNames[Math.floor(Math.random() * cargoNames.length)],
        spec: specs[Math.floor(Math.random() * specs.length)],
        model: models[Math.floor(Math.random() * models.length)],
        quantity: Math.floor(Math.random() * 100) + 1,
        row,
        col,
        layer,
        position: `${row + 1}排${col + 1}列${layer + 1}层`,
        inboundDate: getRandomDate(),
        color: new THREE.Color(0x00ff00)  // 统一绿色
      })
    }
  }

  return data
}

// 生成随机日期
function getRandomDate() {
  const start = new Date(2024, 0, 1)
  const end = new Date()
  const date = new Date(start.getTime() + Math.random() * (end.getTime() - start.getTime()))
  return date.toLocaleDateString('zh-CN')
}

// Z轴偏移量，使货架在Z轴中心
const Z_OFFSET = -((ROWS - 1) * (SHELF_UNIT_SIZE + AISLE_WIDTH)) / 2

// 初始化Three.js场景
function initScene() {
  // 创建场景
  scene = new THREE.Scene()
  scene.background = new THREE.Color(0x1a1a2e)

  // 创建相机 - 以(2排, 20列, 10层)为中心
  // 用户输入格式为 "排-列-层"，所以2排20列10层对应索引(1, 19, 9)
  const targetRow = 1   // 第2排，索引1
  const targetCol = 19  // 第20列，索引19
  const targetLayer = 9 // 第10层，索引9

  const centerX = targetCol * SHELF_UNIT_SIZE
  const centerY = (targetLayer + 0.5) * SHELF_HEIGHT
  const centerZ = targetRow * (SHELF_UNIT_SIZE + AISLE_WIDTH) + Z_OFFSET

  camera = new THREE.PerspectiveCamera(
    60,
    container.value.clientWidth / container.value.clientHeight,
    0.1,
    1000
  )
  camera.position.set(centerX + 80, centerY + 60, centerZ + 100)
  camera.lookAt(centerX, centerY, centerZ)

  // 创建渲染器
  renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setSize(container.value.clientWidth, container.value.clientHeight)
  renderer.setPixelRatio(window.devicePixelRatio)
  renderer.shadowMap.enabled = true
  container.value.appendChild(renderer.domElement)

  // 创建控制器
  controls = new OrbitControls(camera, renderer.domElement)
  controls.target.set(centerX, centerY, centerZ)
  controls.enableDamping = true
  controls.dampingFactor = 0.05
  controls.minDistance = 20
  controls.maxDistance = 300

  // 添加灯光
  addLights()

  // 创建货架
  createShelves()

  // 生成货物
  generateCargo()

  // 添加地面网格
  addGroundGrid()

  // 添加墙体
  // addWalls()
}

// 添加灯光
function addLights() {
  // 环境光
  const ambientLight = new THREE.AmbientLight(0xffffff, 0.4)
  scene.add(ambientLight)

  // 主方向光
  const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8)
  directionalLight.position.set(100, 150, 100)
  directionalLight.castShadow = true
  directionalLight.shadow.mapSize.width = 2048
  directionalLight.shadow.mapSize.height = 2048
  scene.add(directionalLight)

  // 补充方向光
  const directionalLight2 = new THREE.DirectionalLight(0xffffff, 0.3)
  directionalLight2.position.set(-100, 100, -100)
  scene.add(directionalLight2)
}

// 创建货架
function createShelves() {
  const shelfMaterial = new THREE.MeshStandardMaterial({
    color: 0xb0b0b0,  // 金属浅灰色
    metalness: 0.9,
    roughness: 0.2
  })

  const frameMaterial = new THREE.MeshStandardMaterial({
    color: 0x909090,  // 稍深的金属灰色
    metalness: 0.9,
    roughness: 0.2
  })

  // 为每一排创建货架
  for (let row = 0; row < ROWS; row++) {
    const rowGroup = new THREE.Group()
    rowGroup.userData = { row }  // 存储排索引

    for (let col = 0; col < COLS; col++) {
      for (let layer = 0; layer < LAYERS; layer++) {
        // 计算位置
        const x = col * SHELF_UNIT_SIZE
        const y = layer * SHELF_HEIGHT
        const z = 0

        // 创建货位框架
        const frameGroup = createShelfFrame(shelfMaterial, frameMaterial)
        frameGroup.position.set(x, y, z)
        rowGroup.add(frameGroup)

        // 在第一列添加排层标签（每层都添加）
        if (col === 0) {
          const label = createTextLabel(`${row + 1}排${layer + 1}层`)
          label.position.set(-1.5, y + SHELF_HEIGHT / 2, 0)
          rowGroup.add(label)
          labelSprites.push(label)
        }
      }
    }

    // 设置每排的位置（排之间有通道，Z轴居中）
    rowGroup.position.z = row * (SHELF_UNIT_SIZE + AISLE_WIDTH) + Z_OFFSET
    shelfGroups.push(rowGroup)
    scene.add(rowGroup)
  }
}

// 创建文字标签（使用精灵）
function createTextLabel(text) {
  const canvas = document.createElement('canvas')
  const context = canvas.getContext('2d')
  canvas.width = 256
  canvas.height = 64

  // 白色底板
  context.fillStyle = 'rgba(255, 255, 255, 0.95)'
  context.roundRect(0, 0, canvas.width, canvas.height, 8)
  context.fill()

  // 黑色文字
  context.fillStyle = '#333333'
  context.font = 'bold 28px Arial'
  context.textAlign = 'center'
  context.textBaseline = 'middle'
  context.fillText(text, canvas.width / 2, canvas.height / 2)

  const texture = new THREE.CanvasTexture(canvas)
  const material = new THREE.SpriteMaterial({
    map: texture,
    transparent: true
  })
  const sprite = new THREE.Sprite(material)
  sprite.scale.set(3, 0.75, 1)
  return sprite
}

// 创建单个货位框架
function createShelfFrame(shelfMaterial, frameMaterial) {
  const group = new THREE.Group()

  // 货位尺寸
  const width = SHELF_UNIT_SIZE * 0.9
  const height = SHELF_HEIGHT * 0.9
  const depth = SHELF_UNIT_SIZE * 0.9

  // 底板
  const bottomGeometry = new THREE.BoxGeometry(width, 0.1, depth)
  const bottom = new THREE.Mesh(bottomGeometry, shelfMaterial)
  bottom.position.y = 0
  group.add(bottom)

  // 立柱
  const pillarGeometry = new THREE.BoxGeometry(0.1, height, 0.1)

  const positions = [
    [-width/2 + 0.05, height/2, -depth/2 + 0.05],
    [width/2 - 0.05, height/2, -depth/2 + 0.05],
    [-width/2 + 0.05, height/2, depth/2 - 0.05],
    [width/2 - 0.05, height/2, depth/2 - 0.05]
  ]

  positions.forEach(pos => {
    const pillar = new THREE.Mesh(pillarGeometry, frameMaterial)
    pillar.position.set(...pos)
    group.add(pillar)
  })

  return group
}

// 生成货物
function generateCargo() {
  // 清除现有货物
  cargoMeshes.forEach(mesh => scene.remove(mesh))
  cargoMeshes = []

  // 随机生成货物数量 (总货位数的10%-20%)
  const cargoCount = Math.floor(totalSlots.value * (0.1 + Math.random() * 0.1))
  cargoData.value = generateCargoData(cargoCount)

  // 创建货物网格
  cargoData.value.forEach(cargo => {
    const mesh = createCargoMesh(cargo)
    cargoMeshes.push(mesh)
    scene.add(mesh)
  })
}

// 创建货物网格
function createCargoMesh(cargo) {
  const geometry = new THREE.BoxGeometry(
    SHELF_UNIT_SIZE * 0.7,
    SHELF_HEIGHT * 0.6,
    SHELF_UNIT_SIZE * 0.7
  )

  const material = new THREE.MeshStandardMaterial({
    color: cargo.color,
    emissive: 0x33ff33,  // 绿色自发光基础
    emissiveIntensity: 0.3,  // 基础发光强度
    metalness: 0.2,
    roughness: 0.5,
    transparent: false
  })

  const mesh = new THREE.Mesh(geometry, material)

  // 计算位置（Z轴居中）
  const x = cargo.col * SHELF_UNIT_SIZE
  const y = cargo.layer * SHELF_HEIGHT + SHELF_HEIGHT * 0.3
  const z = cargo.row * (SHELF_UNIT_SIZE + AISLE_WIDTH) + Z_OFFSET

  mesh.position.set(x, y, z)
  mesh.userData = cargo
  mesh.castShadow = true
  mesh.receiveShadow = true

  return mesh
}

// 添加地面网格
function addGroundGrid() {
  const gridHelper = new THREE.GridHelper(
    COLS * SHELF_UNIT_SIZE + 20,
    COLS + 10,
    0x444444,
    0x222222
  )
  gridHelper.position.x = (COLS * SHELF_UNIT_SIZE) / 2 - SHELF_UNIT_SIZE / 2
  gridHelper.position.z = 0  // Z轴居中
  scene.add(gridHelper)

  // 地面
  const groundGeometry = new THREE.PlaneGeometry(
    COLS * SHELF_UNIT_SIZE + 40,
    ROWS * (SHELF_UNIT_SIZE + AISLE_WIDTH) + 40
  )
  const groundMaterial = new THREE.MeshStandardMaterial({
    color: 0x4a4a5a,
    roughness: 0.7,
    transparent: false
  })
  const ground = new THREE.Mesh(groundGeometry, groundMaterial)
  ground.rotation.x = -Math.PI / 2
  ground.position.x = (COLS * SHELF_UNIT_SIZE) / 2 - SHELF_UNIT_SIZE / 2
  ground.position.z = 0  // Z轴居中
  ground.position.y = -0.1
  ground.receiveShadow = true
  scene.add(ground)
}

// 添加墙体
function addWalls() {
  const wallMaterial = new THREE.MeshStandardMaterial({
    color: 0xf5f5f5,
    roughness: 1.0,
    metalness: 0
  })

  // 第一列的左侧墙 - 覆盖所有行的深度
  const leftWallWidth = 0.3
  const leftWallX = -leftWallWidth / 2 - SHELF_UNIT_SIZE / 2
  const leftWallHeight = LAYERS * SHELF_HEIGHT + 2
  const leftWallDepth = ROWS * (SHELF_UNIT_SIZE + AISLE_WIDTH)
  
  const leftWallGeometry = new THREE.BoxGeometry(leftWallWidth, leftWallHeight, leftWallDepth)
  const leftWall = new THREE.Mesh(leftWallGeometry, wallMaterial)
  const leftWallZ = Z_OFFSET + (ROWS * (SHELF_UNIT_SIZE + AISLE_WIDTH)) / 2 - (SHELF_UNIT_SIZE + AISLE_WIDTH) / 2
  leftWall.position.set(leftWallX, leftWallHeight / 2, leftWallZ)
  leftWall.castShadow = true
  leftWall.receiveShadow = true
  scene.add(leftWall)

  // 第一排的后侧墙 - 覆盖所有列的长度
  const backWallWidth = 0.3
  const backWallZ = Z_OFFSET - (SHELF_UNIT_SIZE + AISLE_WIDTH) / 2 - backWallWidth / 2
  const backWallHeight = LAYERS * SHELF_HEIGHT + 2
  const backWallLength = COLS * SHELF_UNIT_SIZE
  
  const backWallGeometry = new THREE.BoxGeometry(backWallLength, backWallHeight, backWallWidth)
  const backWall = new THREE.Mesh(backWallGeometry, wallMaterial)
  backWall.position.set(COLS * SHELF_UNIT_SIZE / 2, backWallHeight / 2, backWallZ)
  backWall.castShadow = true
  backWall.receiveShadow = true
  scene.add(backWall)
}


// 处理鼠标点击
function onMouseClick(event) {
  const rect = container.value.getBoundingClientRect()
  mouse.x = ((event.clientX - rect.left) / rect.width) * 2 - 1
  mouse.y = -((event.clientY - rect.top) / rect.height) * 2 + 1

  raycaster.setFromCamera(mouse, camera)
  const intersects = raycaster.intersectObjects(cargoMeshes)

  if (intersects.length > 0) {
    const clickedMesh = intersects[0].object
    selectedCargo.value = clickedMesh.userData

    // 计算弹窗位置
    modalStyle.value = {
      left: `${event.clientX + 10}px`,
      top: `${event.clientY + 10}px`
    }

    // 高亮选中的货物
    highlightCargo(clickedMesh)
  }
}

// 高亮货物
let highlightedMesh = null
let originalColor = null
let originalEmissive = null

function highlightCargo(mesh) {
  // 恢复之前高亮的货物
  if (highlightedMesh && highlightedMesh !== mesh) {
    highlightedMesh.material.emissive.setHex(originalEmissive || 0x000000)
  }

  highlightedMesh = mesh
  originalEmissive = 0x33ff33  // 保存原始发光色
  // 电灯发光效果 - 亮绿色
  mesh.material.emissive.setHex(0x88ff88)
}

// 关闭弹窗
function closeModal() {
  selectedCargo.value = null
  if (highlightedMesh) {
    highlightedMesh.material.emissive.setHex(0x33ff33)  // 恢复基础发光
    highlightedMesh = null
  }
}

// ESC键关闭弹窗
function onEscKey(event) {
  if (event.key === 'Escape' && selectedCargo.value) {
    closeModal()
  }
}

// 导航到指定位置
function navigateToLocation() {
  const input = locationInput.value.trim()
  const match = input.match(/^(\d+)-(\d+)-(\d+)$/)

  if (!match) {
    alert('请输入正确的格式，如: 2-20-10')
    return
  }

  const row = parseInt(match[1]) - 1  // 转换为0索引
  const col = parseInt(match[2]) - 1
  const layer = parseInt(match[3]) - 1

  // 验证范围
  if (row < 0 || row >= ROWS || col < 0 || col >= COLS || layer < 0 || layer >= LAYERS) {
    alert(`位置超出范围，请输入: 1-${ROWS}排, 1-${COLS}列, 1-${LAYERS}层`)
    return
  }

  // 计算目标位置的世界坐标
  const targetX = col * SHELF_UNIT_SIZE
  const targetY = layer * SHELF_HEIGHT + SHELF_HEIGHT * 0.3
  const targetZ = row * (SHELF_UNIT_SIZE + AISLE_WIDTH) + Z_OFFSET

  // 移动相机到目标位置（放大视角，距离更近）
  camera.position.set(targetX + 15, targetY + 12, targetZ + 20)
  controls.target.set(targetX, targetY, targetZ)
  controls.update()

  // 查找该位置是否有货物
  const cargoMesh = cargoMeshes.find(mesh => {
    const cargo = mesh.userData
    return cargo.row === row && cargo.col === col && cargo.layer === layer
  })

  if (cargoMesh) {
    // 找到货物，高亮并显示信息
    selectedCargo.value = cargoMesh.userData
    modalStyle.value = {
      left: '50%',
      top: '50%',
      transform: 'translate(-50%, -50%)'
    }
    highlightCargo(cargoMesh)
  } else {
    // 没有货物，关闭之前的弹窗
    closeModal()
  }
}

// 重置相机视角
function resetCamera() {
  // 以2排20列10层为中心
  const targetRow = 1   // 第2排，索引1
  const targetCol = 19  // 第20列，索引19
  const targetLayer = 9 // 第10层，索引9

  const centerX = targetCol * SHELF_UNIT_SIZE
  const centerY = (targetLayer + 0.5) * SHELF_HEIGHT
  const centerZ = targetRow * (SHELF_UNIT_SIZE + AISLE_WIDTH) + Z_OFFSET

  camera.position.set(centerX + 80, centerY + 60, centerZ + 100)
  controls.target.set(centerX, centerY, centerZ)
  controls.update()
}

// 重新生成货物
function regenerateCargo() {
  closeModal()
  generateCargo()
}

// 切换排的显示/隐藏 - 点击只显示该排
function toggleRow(rowIndex) {
  visibleRows.value = [rowIndex]
  updateRowVisibility()
}

// 显示全部排
function showAllRows() {
  visibleRows.value = [...Array(ROWS).keys()]
  updateRowVisibility()
}

// 更新排的可见性
function updateRowVisibility() {
  shelfGroups.forEach((group, index) => {
    group.visible = visibleRows.value.includes(index)
  })

  // 更新货物的可见性
  cargoMeshes.forEach(mesh => {
    const cargo = mesh.userData
    mesh.visible = visibleRows.value.includes(cargo.row)
  })
}

// 动画循环
function animate() {
  requestAnimationFrame(animate)
  controls.update()
  renderer.render(scene, camera)
}

// 处理窗口大小变化
function onWindowResize() {
  if (!container.value) return

  camera.aspect = container.value.clientWidth / container.value.clientHeight
  camera.updateProjectionMatrix()
  renderer.setSize(container.value.clientWidth, container.value.clientHeight)
}

// 生命周期
onMounted(() => {
  initScene()
  animate()

  container.value.addEventListener('click', onMouseClick)
  window.addEventListener('resize', onWindowResize)
  window.addEventListener('keydown', onEscKey)
})

onUnmounted(() => {
  container.value?.removeEventListener('click', onMouseClick)
  window.removeEventListener('resize', onWindowResize)
  window.removeEventListener('keydown', onEscKey)

  if (renderer) {
    renderer.dispose()
    container.value?.removeChild(renderer.domElement)
  }
})
</script>

<style scoped>
.warehouse-container {
  width: 100vw;
  height: 100vh;
  position: relative;
  overflow: hidden;
}

.canvas-container {
  width: 100%;
  height: 100%;
}

.cargo-modal {
  position: fixed;
  background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
  border-radius: 12px;
  padding: 0;
  min-width: 280px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
  z-index: 1000;
  border: 1px solid rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 20px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.modal-header h3 {
  margin: 0;
  color: #fff;
  font-size: 18px;
}

.close-btn {
  background: none;
  border: none;
  color: #fff;
  font-size: 24px;
  cursor: pointer;
  opacity: 0.7;
  transition: opacity 0.3s;
  padding: 0;
  line-height: 1;
}

.close-btn:hover {
  opacity: 1;
}

.modal-body {
  padding: 15px 20px;
}

.info-row {
  display: flex;
  justify-content: space-between;
  padding: 8px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.info-row:last-child {
  border-bottom: none;
}

.label {
  color: rgba(255, 255, 255, 0.7);
  font-size: 14px;
}

.value {
  color: #fff;
  font-weight: 500;
  font-size: 14px;
}

.control-panel {
  position: fixed;
  top: 20px;
  left: 20px;
  background: rgba(30, 60, 114, 0.9);
  padding: 20px;
  border-radius: 12px;
  color: #fff;
  min-width: 200px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.control-panel h4 {
  margin: 0 0 15px 0;
  font-size: 16px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.2);
  padding-bottom: 10px;
}

.control-panel p {
  margin: 8px 0;
  font-size: 14px;
}

.btn-group {
  margin-top: 15px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.btn-group button {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border: none;
  color: #fff;
  padding: 10px 15px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.3s;
}

.btn-group button:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.location-input {
  margin-top: 15px;
  padding-top: 15px;
  border-top: 1px solid rgba(255, 255, 255, 0.2);
}

.location-input label {
  display: block;
  margin-bottom: 8px;
  font-size: 14px;
  color: rgba(255, 255, 255, 0.9);
}

.input-group {
  display: flex;
  gap: 8px;
}

.input-group input {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 6px;
  background: rgba(255, 255, 255, 0.1);
  color: #fff;
  font-size: 14px;
  outline: none;
  transition: all 0.3s;
}

.input-group input::placeholder {
  color: rgba(255, 255, 255, 0.5);
}

.input-group input:focus {
  border-color: #667eea;
  background: rgba(255, 255, 255, 0.15);
}

.input-group button {
  padding: 8px 16px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border: none;
  border-radius: 6px;
  color: #fff;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.3s;
  white-space: nowrap;
}

.input-group button:hover {
  transform: translateY(-1px);
  box-shadow: 0 2px 10px rgba(102, 126, 234, 0.4);
}

.input-hint {
  margin-top: 6px;
  font-size: 12px;
  color: rgba(255, 255, 255, 0.5);
}

.tips {
  position: fixed;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(0, 0, 0, 0.7);
  color: #fff;
  padding: 10px 20px;
  border-radius: 20px;
  font-size: 13px;
  white-space: nowrap;
}

.tips p {
  margin: 0;
}
</style>
