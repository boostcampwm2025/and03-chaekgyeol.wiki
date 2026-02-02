# Canvas Memo 화면 구현 문서

## 1. 개요

Canvas Memo는 소설의 등장인물(노드)과 그들 간의 관계(엣지), 그리고 구절(인용문)을 2D 캔버스 위에 자유롭게 배치하고 시각화하는 화면입니다.

### 핵심 기능

- **유한 캔버스**: 2000dp × 2000dp 크기의 넓은 작업 공간
- **뷰포트 제어**: 핀치 줌/버튼으로 확대·축소, 드래그로 이동
- **노드 관리**: 등장인물 노드와 구절 노드를 자유롭게 배치
- **관계 시각화**: 노드 간 관계를 꺾은선으로 연결하고 라벨 표시
- **직관적 제스처**: 탭, 드래그, 핀치 제스처로 모든 기능 제어

---

## 2. 캔버스 UI 구조

### 2.1 이중 Box 구조

Canvas Memo는 **제스처 감지 영역**과 **실제 렌더링 영역**을 분리하는 이중 Box 구조를 사용합니다.

### 외부 Box: 제스처 감지 레이어

```kotlin
Box(
    modifier = Modifier
        .fillMaxSize()
        .pointerInput(uiState.quoteToPlace) {
            // 구절 배치 모드일 때만 탭 감지
            if (uiState.quoteToPlace != null) {
                detectTapGestures { tapOffset ->
                    onAction(CanvasMemoAction.TapCanvas(tapOffset))
                }
            }
        }
        .pointerInput(Unit) {
            // 핀치 줌 + 드래그 이동
            detectTransformGestures { centroid, pan, zoom, _ ->
                onAction(
                    CanvasMemoAction.ZoomCanvasByGesture(
                        centroid = centroid,    // 두 손가락 중심점
                        moveOffset = pan,       // 드래그 방향/거리
                        zoomChange = zoom       // 확대/축소 배율
                    )
                )
            }
        }
)

```

**설계 이유**:

- 전체 화면 영역에서 제스처를 감지해야 함
- 캔버스가 확대/축소되어도 제스처 감지 영역은 고정
- 여러 제스처를 독립적으로 처리 (탭, 드래그, 핀치)

### 내부 Box: 캔버스 렌더링 레이어

```kotlin
Box(
    modifier = Modifier
        .size(CANVAS_SIZE)   // 2000.dp × 2000.dp
        .graphicsLayer {
            scaleX = uiState.zoomScale
            scaleY = uiState.zoomScale
            translationX = uiState.canvasViewOffset.x
            translationY = uiState.canvasViewOffset.y
            transformOrigin = TransformOrigin(0f, 0f)  // 좌상단 기준
        }
) {
    // 실제 콘텐츠 렌더링
}

```

**설계 이유**:

- `graphicsLayer`는 GPU 가속을 통해 효율적인 변환 수행
- CPU 기반 레이아웃 재계산 없이 시각적 변환만 적용
- `transformOrigin(0f, 0f)`: 좌상단을 고정점으로 설정하여 일관된 변환

### 3.2 캔버스 크기 결정

```kotlin
private object CanvasMemoScreenValues {
    val CANVAS_SIZE = 2000.dp
}

```

**2000dp를 선택한 이유**:

1. **충분한 작업 공간**: 많은 노드와 관계를 배치할 수 있는 넓은 영역
2. **성능 균형**: 너무 크면 메모리 사용량 증가, 너무 작으면 공간 부족
3. **일반적인 디바이스 지원**: 대부분의 스마트폰/태블릿에서 원활한 렌더링
4. **확대 시 품질**: 200% 확대 시에도 충분한 디테일 유지

### 3.3 clipToBounds의 중요성

```kotlin
Box(
    modifier = Modifier
        .fillMaxSize()
        .padding(innerPadding)
        .clipToBounds()  // 캔버스 영역 밖 콘텐츠 제거
)

```

**필수 적용 이유**:

- 캔버스가 화면 밖으로 이동했을 때 보이지 않아야 할 부분 제거
- 성능 최적화: 화면 밖 요소는 렌더링하지 않음
- 깔끔한 UI: 상단바/하단바를 침범하지 않음

---

## 3. 뷰포트 시스템 (확대/축소/이동)

### 3.1 상태 관리

```kotlin
data class CanvasMemoUiState(
    val zoomScale: Float = 1f,                      // 현재 확대·축소 비율
    val canvasViewOffset: Offset = Offset.Zero,     // 캔버스 이동 위치
    // ...
)

```

| 속성 | 기본값 | 범위 | 의미 |
| --- | --- | --- | --- |
| `zoomScale` | 1.0f | 0.5f ~ 2.0f | 50% ~ 200% 확대/축소 |
| `canvasViewOffset` | (0, 0) | -1000 ~ +1000 | x, y 방향 이동 |

### 3.2 제한값 설정

```kotlin
private object CanvasZoomValues {
    const val ZOOM_STEP = 0.2f        // 버튼 클릭당 증감량
    const val MIN_ZOOM = 0.5f         // 최소 50%
    const val MAX_ZOOM = 2.0f         // 최대 200%
    const val MAX_MOVE_RANGE = 1000f  // 이동 범위 제한
}

```

**제한값을 설정한 이유**:

1. **MIN/MAX_ZOOM**: 너무 축소하면 내용을 볼 수 없고, 너무 확대하면 품질 저하
2. **ZOOM_STEP**: 한 번에 20%씩 변경하여 부드러운 UX 제공
3. **MAX_MOVE_RANGE**: 캔버스를 너무 멀리 이동하면 위치를 잃을 수 있음

### 3.3 핀치 제스처로 확대·축소

### 중심점 기준 스케일링

핀치 줌에서 가장 중요한 문제는 **사용자가 손가락을 모은 중심점을 기준으로 확대/축소**되어야 하지만, `graphicsLayer`의 변환 원점은 좌상단(0, 0)이라는 점입니다.

**문제 상황**:

```
사용자가 화면 중앙(centroid)을 핀치
    ↓
graphicsLayer는 좌상단(0,0) 기준으로 확대
    ↓
결과: 화면이 의도하지 않은 방향으로 이동

```

**해결 방법**: 중심점 보상 계산

```kotlin
val newCanvasViewOffset = clampCanvasViewOffset(
    (it.canvasViewOffset - centroid) * scaleRatio + centroid + moveOffset
)

```

**단계별 설명**:

```
1. currentOffset - centroid
   → 현재 오프셋을 중심점 기준 상대 좌표로 변환

2. × scaleRatio
   → 스케일 변화율만큼 상대 좌표 스케일링

3. + centroid
   → 다시 화면 좌표계로 복원

4. + pan
   → 드래그 이동량 추가

```

**예시**:

```
현재 offset: (100, 100)
중심점 centroid: (500, 500)
스케일 변화: 1.0 → 1.2 (scaleRatio = 1.2)

계산:
(100 - 500) × 1.2 + 500 = -400 × 1.2 + 500 = -480 + 500 = 20

결과: offset이 (100, 100) → (20, 20)으로 변경
→ 중심점(500, 500)을 기준으로 확대된 것처럼 보임

```

### 전체 구현

```kotlin
private fun handleZoomCanvasByGesture(
    centroid: Offset,
    moveOffset: Offset,
    zoomChange: Float
) {
    _uiState.update {
        val oldZoomScale = it.zoomScale

        // 새 스케일 계산 (범위 제한)
        val newZoomScale = (oldZoomScale * zoomChange)
            .coerceIn(MIN_ZOOM, MAX_ZOOM)

        val scaleRatio = newZoomScale / oldZoomScale

        // 중심점 기준 오프셋 재계산
        val newCanvasViewOffset = clampCanvasViewOffset(
            (it.canvasViewOffset - centroid) * scaleRatio
                + centroid
                + moveOffset
        )

        it.copy(
            zoomScale = newZoomScale,
            canvasViewOffset = newCanvasViewOffset
        )
    }
}

```

### 3.4 버튼으로 확대·축소

```kotlin
private fun handleZoomIn() {
    _uiState.update {
        it.copy(
            zoomScale = (it.zoomScale + ZOOM_STEP)
                .coerceIn(MIN_ZOOM, MAX_ZOOM)
        )
    }
}

```

**버튼 방식의 특징**:

- `canvasViewOffset`은 변경하지 않음
- 현재 보고 있는 위치를 중심으로 확대/축소
- 단순하고 예측 가능한 동작

### 3.5 이동 범위 제한

```kotlin
private fun clampCanvasViewOffset(offset: Offset): Offset {
    val max =  MAX_MOVE_RANGE   //  1000f
    val min = -MAX_MOVE_RANGE   // -1000f
    return Offset(
        x = offset.x.coerceIn(min, max),
        y = offset.y.coerceIn(min, max)
    )
}

```

**제한이 필요한 이유**:

- 무제한 이동 시 캔버스를 완전히 잃을 수 있음
- 사용자가 "원점으로 돌아가는" 기준점이 필요
- 극단적인 오프셋 값으로 인한 렌더링 문제 방지

---

## 4. 노드(아이템) 시스템

### 4.1 노드 타입 설계

```kotlin
sealed class MemoNodeUiModel {
    abstract val node: MemoNode
    abstract val isSelected: Boolean

    data class CharacterNodeUiModel(
        override val node: CharacterNode,
        override val isSelected: Boolean = false
    ) : MemoNodeUiModel()

    data class QuoteNodeUiModel(
        override val node: QuoteNode,
        override val isSelected: Boolean = false
    ) : MemoNodeUiModel()
}

```

**Sealed Class를 사용한 이유**:

1. **타입 안정성**: 컴파일 타임에 모든 노드 타입 체크
2. **Exhaustive When**: when 표현식에서 모든 케이스 강제
3. **확장 용이성**: 새로운 노드 타입 추가 시 컴파일 에러로 누락 방지

### 4.2 DraggableCanvasItem 컴포넌트

모든 캔버스 아이템의 공통 래퍼 컴포넌트입니다.

```kotlin
@Composable
fun DraggableCanvasItem(
    nodeId: String,
    worldOffset: Offset,
    onMove: (Offset) -> Unit,
    onSizeChanged: (IntSize) -> Unit,
    modifier: Modifier = Modifier,
    content: @Composable BoxScope.() -> Unit,
    onClick: ((String) -> Unit)? = null,
    draggable: Boolean = true,
)

```

### 파라미터 설명

| 파라미터 | 타입 | 역할 |
| --- | --- | --- |
| `nodeId` | String | 노드 고유 식별자 (제스처 키로 사용) |
| `worldOffset` | Offset | 캔버스 좌표계에서의 위치 |
| `onMove` | (Offset) -> Unit | 드래그 시 이동량 콜백 |
| `onSizeChanged` | (IntSize) -> Unit | 크기 측정 완료 시 콜백 |
| `content` | @Composable | 실제 노드 UI (NodeItem, QuoteItem 등) |
| `onClick` | ((String) -> Unit)? | 탭 이벤트 핸들러 (null이면 비활성화) |
| `draggable` | Boolean | 드래그 활성화 여부 |

### 위치 지정 방식

```kotlin
Box(
    modifier = modifier
        .graphicsLayer {
            translationX = worldOffset.x
            translationY = worldOffset.y
        }
)

```

**graphicsLayer를 사용한 이유**:

- **성능**: 레이아웃 재계산 없이 GPU에서 변환 수행
- **부드러운 애니메이션**: 60fps 드래그 이동 가능
- **배치 독립성**: 각 아이템이 독립적으로 위치 지정

**offset() modifier를 사용하지 않은 이유**:

- `offset()`은 레이아웃 단계에서 처리되어 성능 저하
- 확대/축소 시 `graphicsLayer`와 결합이 복잡해짐

### 5.3 크기 측정 시스템

### 왜 크기를 측정해야 하나?

관계 엣지를 그릴 때 **노드의 중심점이나 테두리에서 선이 시작/끝나야** 자연스럽습니다. 하지만 Compose는 렌더링 전에는 크기를 알 수 없습니다.

```kotlin
var nodeSizes by remember { mutableStateOf<Map<String, IntSize>>(emptyMap()) }

```

### 크기 측정 흐름

```
1. DraggableCanvasItem 렌더링
    ↓
2. onGloballyPositioned { coords -> ... }
    ↓
3. coords.size 측정
    ↓
4. onSizeChanged(coords.size) 콜백
    ↓
5. Screen 레벨의 nodeSizes 맵 업데이트
    ↓
6. Arrows 컴포저블에서 크기 활용

```

### 구현

```kotlin
.onGloballyPositioned { coords ->
    onSizeChanged(coords.size)
}

```

```kotlin
// Screen에서
onSizeChanged = { size ->
    nodeSizes = nodeSizes + (uiModel.node.id to size)
}

```

### 4.4 드래그 제스처 처리

```kotlin
.then(
    if (draggable) {
        Modifier.pointerInput(nodeId) {
            detectDragGestures { change, dragAmount ->
                change.consume()
                onMove(dragAmount)
            }
        }
    } else Modifier
)

```

**중요 포인트**:

1. **`pointerInput(nodeId)`**: 각 노드마다 독립적인 제스처 감지
2. **`change.consume()`**: 이벤트 소비로 상위로 전파 방지
3. **`dragAmount`**: 절대 좌표가 아닌 이동량(delta)만 전달
4. **`draggable` 플래그**: 관계 추가 모드에서는 드래그 비활성화

### 관계 추가 모드에서 드래그 비활성화

```kotlin
val isDraggable = uiState.relationAddStep == RelationAddStep.NONE

DraggableCanvasItem(
    draggable = isDraggable,
    // ...
)

```

**이유**: 관계 추가 시 노드를 선택해야 하므로, 드래그 제스처가 선택을 방해하면 안 됨

### 4.5 탭 제스처와 드래그 제스처의 공존

```kotlin
.then(
    if (onClick != null) {
        Modifier.pointerInput(nodeId) {
            detectTapGestures(
                onTap = { onClick(nodeId) }
            )
        }
    } else Modifier
)
.then(
    if (draggable) {
        Modifier.pointerInput(nodeId) {
            detectDragGestures { change, dragAmount ->
                change.consume()
                onMove(dragAmount)
            }
        }
    } else Modifier
)

```

**제스처 우선순위**:

1. 사용자가 손가락을 대고 움직이면 → `detectDragGestures` 감지
2. 사용자가 손가락을 대고 떼면 → `detectTapGestures` 감지
3. Compose가 자동으로 구분하여 적절한 제스처만 트리거

---

## 5. 관계 엣지 렌더링

### 5.1 Canvas를 사용한 커스텀 렌더링

```kotlin
@Composable
fun Arrows(
    arrows: List<EdgeUiModel>,
    items: Map<String, MemoNodeUiModel>,
    nodeSizes: Map<String, IntSize>,
) {
    val textMeasurer = rememberTextMeasurer()

    Canvas(modifier = Modifier.fillMaxSize()) {
        arrows.forEach { edge ->
            // 엣지 렌더링 로직
        }
    }
}

```

**Canvas를 선택한 이유**:

1. **성능**: 한 번의 drawScope에서 모든 엣지를 그려 효율적
2. **유연성**: Path를 사용한 복잡한 형태 자유롭게 구현
3. **메모리**: 각 엣지를 별도 Composable로 만들지 않아 메모리 절약

**LazyColumn이나 개별 Composable을 사용하지 않은 이유**:

- 엣지는 정적이고 개수가 제한적 (보통 수십 개 이하)
- 재사용 메커니즘보다 일괄 렌더링이 더 빠름

### 5.2 엣지 경로 계산: 꺾은선 설계

### 시작점과 끝점 계산

```kotlin
val fromNode = items[edge.edge.fromId]
val toNode = items[edge.edge.toId]
val fromSize = nodeSizes[edge.edge.fromId] ?: IntSize.Zero
val toSize = nodeSizes[edge.edge.toId] ?: IntSize.Zero

if (fromNode != null && toNode != null) {
    // 시작점: fromNode의 우측 중앙
    val start = fromNode.node.offset + Offset(
        fromSize.width.toFloat(),
        fromSize.height / 2f
    )

    // 끝점: toNode의 좌측 중앙
    val end = toNode.node.offset + Offset(
        0f,
        toSize.height / 2f
    )
}

```

**설계 결정**:

- **우측 중앙 → 좌측 중앙**: 좌→우 읽기 방향에 맞는 자연스러운 흐름
- **중앙 정렬**: 노드 높이가 달라도 시각적으로 균형있음

### 꺾은선 경로

```kotlin
val midX = (start.x + end.x) / 2

val path = Path().apply {
    moveTo(start.x, start.y)     // 시작점
    lineTo(midX, start.y)        // 우측으로 직진
    lineTo(midX, end.y)          // 아래로 꺾임
    lineTo(end.x, end.y)         // 끝점까지 직진
}

drawPath(
    path = path,
    color = Color.Black,
    style = Stroke(width = 4f)
)

```

### 5.3 엣지 라벨 렌더링

```kotlin
val label = edge.edge.name

if (label.isNotEmpty()) {
    val textLayoutResult = textMeasurer.measure(label)
    val textWidth = textLayoutResult.size.width
    val textHeight = textLayoutResult.size.height

    // 라벨 위치: 중간 세로선의 중앙
    val textPos = Offset(
        x = midX - textWidth / 2,
        y = (start.y + end.y) / 2 - textHeight / 2
    )

    // 배경 사각형 (텍스트가 선과 겹치지 않도록)
    drawRect(
        color = Color.White,
        topLeft = textPos,
        size = Size(textWidth.toFloat(), textHeight.toFloat())
    )

    // 텍스트 그리기
    drawText(
        textLayoutResult = textLayoutResult,
        topLeft = textPos
    )
}

```

**구현 세부사항**:

1. **rememberTextMeasurer**: 텍스트 크기를 미리 측정하여 정확한 배치
2. **배경 사각형**: 선과 텍스트가 겹치면 가독성 저하 → 흰색 배경으로 분리
3. **중앙 정렬**: `midX - textWidth / 2`로 수평 중앙, `(start.y + end.y) / 2`로 수직 중앙

**라벨 위치 선택 이유**:

- 경로의 중간점에 배치하여 어느 엣지의 라벨인지 명확
- 노드와 너무 가깝지 않아 혼란 방지
- 여러 엣지가 있어도 각자의 라벨 영역 확보

---

## 6. 제스처 처리 시스템

### 6.1 제스처 계층 구조

```
외부 Box (캔버스 뷰포트)
├── detectTransformGestures (핀치 줌 + 드래그 이동)
└── detectTapGestures (구절 배치)

내부 Box (캔버스 콘텐츠)
└── DraggableCanvasItem × N
    ├── detectTapGestures (노드 선택)
    └── detectDragGestures (노드 이동)

```

### 6.2 제스처 충돌 방지 전략

### 문제 상황

여러 제스처가 겹치면 의도하지 않은 동작이 발생할 수 있습니다.

### 해결 방법

**1. 조건부 제스처 활성화**

```kotlin
.pointerInput(uiState.quoteToPlace) {
    if (uiState.quoteToPlace != null) {
        detectTapGestures { tapOffset ->
            onAction(CanvasMemoAction.TapCanvas(tapOffset))
        }
    }
}

```

구절 배치 모드가 아니면 탭 제스처 비활성화

**2. 제스처 소비 (consume)**

```kotlin
detectDragGestures { change, dragAmount ->
    change.consume()  // 이벤트 소비로 상위로 전파 방지
    onMove(dragAmount)
}

```

하위 컴포넌트에서 제스처를 소비하면 상위로 전파되지 않음

**3. 모드별 제스처 활성화**

```kotlin
val isDraggable = uiState.relationAddStep == RelationAddStep.NONE

DraggableCanvasItem(
    draggable = isDraggable,
    onClick = if (relationAddStep != NONE) { nodeId -> ... } else null
)

```

관계 추가 모드에서는 드래그 비활성화, 탭만 활성화

### 6.3 구절 배치 플로우

```
1. 하단바에서 "구절" 버튼 클릭
    ↓
2. AddQuoteBottomSheet 표시
    ↓
3. 구절 선택 또는 새 구절 작성
    ↓
4. uiState.quoteToPlace에 구절 데이터 저장
    ↓
5. detectTapGestures 활성화
    ↓
6. 사용자가 캔버스 탭
    ↓
7. TapCanvas Action → 해당 위치에 구절 노드 생성
    ↓
8. uiState.quoteToPlace = null (배치 모드 종료)

```

### 구절 크기 미리 측정

배치 전에 구절 아이템의 크기를 알아야 중앙 정렬이 가능합니다.

```kotlin
if (uiState.quoteToPlace != null && uiState.quoteItemSizePx == null) {
    Box(
        modifier = Modifier.alpha(0f)  // 보이지 않게
    ) {
        QuoteItem(
            quote = uiState.quoteToPlace.content,
            page = uiState.quoteToPlace.page,
            onSizeChanged = { size ->
                onAction(CanvasMemoAction.UpdateQuoteItemSize(size))
            }
        )
    }
}

```

**측정 이유**:

- 탭한 위치가 아이템의 중앙이 되도록 offset 조정
- `alpha(0f)`로 보이지 않게 하되, 레이아웃 측정은 수행

---

## 8. 성능 최적화 고려사항

### 8.1 graphicsLayer 활용

```kotlin
.graphicsLayer {
    scaleX = uiState.zoomScale
    scaleY = uiState.zoomScale
    translationX = uiState.canvasViewOffset.x
    translationY = uiState.canvasViewOffset.y
    transformOrigin = TransformOrigin(0f, 0f)
}

```

**성능 이점**:

1. **GPU 가속**: 변환이 GPU에서 수행되어 CPU 부하 최소화
2. **레이아웃 재계산 불필요**: 시각적 변환만 적용, 측정/배치 단계 스킵
3. **60fps 유지**: 부드러운 핀치 줌 및 드래그 이동 가능

### 8.2 Canvas를 통한 일괄 렌더링

```kotlin
Canvas(modifier = Modifier.fillMaxSize()) {
    arrows.forEach { edge ->
        // 모든 엣지를 한 번의 drawScope에서 렌더링
    }
}

```

**성능 이점**:

- 각 엣지를 별도 Composable로 만들지 않아 메모리 절약
- 한 번의 draw 호출로 모든 엣지 렌더링
- 재구성 범위 최소화

### 8.3 상태 호이스팅과 재구성 범위 최소화

```kotlin
var nodeSizes by remember { mutableStateOf<Map<String, IntSize>>(emptyMap()) }
```

**노드 크기를 Screen 레벨에서 관리하는 이유**:

- ViewModel에 넣으면 크기 변경 시마다 전체 UiState 재구성
- Screen 레벨 State로 분리하여 Arrows만 재구성
- 불필요한 ViewModel 업데이트 방지

### 8.4 clipToBounds로 렌더링 범위 제한

```kotlin
.clipToBounds()

```

**성능 이점**:

- 화면 밖 요소는 렌더링하지 않음
- GPU 부하 감소
- 오버드로우 방지

---

## 9. UI/UX 디자인 결정사항

### 9.1 확대/축소 버튼 배치

```kotlin
ToolExpandableButton(
    modifier = Modifier
        .align(Alignment.BottomStart)
        .padding(start = And03Padding.PADDING_XS),
    actions = listOf(
        ToolAction(iconRes = R.drawable.ic_add_filled, ...),
        ToolAction(iconRes = R.drawable.ic_remove_filled, ...),
        ToolAction(iconRes = R.drawable.ic_fit_screen, ...)
    )
)

```

**좌하단 배치 이유**:

- **접근성**: 왼손 엄지로 쉽게 닿는 위치

### 9.2 동적 하단바

```kotlin
when {
    uiState.isBottomBarVisible -> MainBottomBar(...)
    uiState.quoteToPlace != null -> AlertMessageCard("배치할 위치를 탭하세요")
}

```

**상황별 변경 이유**:

1. **명확한 가이드**: 현재 모드에 맞는 UI 제공
2. **실수 방지**: 배치 모드에서는 다른 기능 비활성화
3. **취소 옵션 제공**: 사용자가 언제든 모드 종료 가능

### 9.3 관계 추가 플로우의 단계별 피드백

```kotlin
if (uiState.relationAddStep == RelationAddStep.READY) {
    AlertMessageCard(message = "관계를 시작할 인물을 선택해 주세요.")
}

if (uiState.relationAddStep == RelationAddStep.FROM_ONLY) {
    AlertMessageCard(message = "연결할 다른 인물을 선택해 주세요.")
}

```

**단계별 안내 이유**:

1. **학습 곡선 완화**: 처음 사용자도 쉽게 이해
2. **진행 상황 표시**: 현재 어느 단계인지 명확
3. **혼란 방지**: 다음에 무엇을 해야 하는지 명시

### 10.4 현재 좌표 표시

**개발 중 유용성**:

1. **상단 배치의 이유:** 캔버스 조작은 주로 화면 중앙과 하단에서 활발하게 이루어집니다. 사용자의 시야와 손가락 동선에 방해를 주지 않으면서도, 필요할 때 즉시 확인할 수 있도록 화면 상단에 위치
2. **공간 인지 능력 향상:** 넓은 캔버스 특성상 현재 내가 어느 좌표에 있는지 수치로 보여줌
3. **확대/축소 피드백:** 핀치 줌 동작 시 배율(% 단위)이 실시간으로 변하는 것을 보여주어, 현재 데이터가 어느 정도로 상세하게 표현되고 있는지 직관적인 정보를 제공

---

## 11. 향후 개선 가능 영역

### 11.1 성능 개선

1. **노드 가시성 체크**
    - 현재: 모든 노드 렌더링
    - 개선: 화면 밖 노드는 렌더링 스킵 (Viewport Culling)

### 11.2 UX 개선

1. **애니메이션 추가**
    - 버튼 확대/축소 시 스무스 애니메이션
    - 노드 추가/삭제 시 페이드 인/아웃
2. **멀티 선택**
    - 여러 노드 선택 후 선택된 노드들 일괄 이동

### 11.3 기능 확장

1. **실행 취소/재실행**
    - 노드 이동, 관계 추가 등의 작업 취소

---

## 핵심 수식 정리

### A. 중심점 기준 스케일링

```
newOffset = (currentOffset - centroid) × scaleRatio + centroid + pan

```

### B. 엣지 시작/끝점

```
start = fromNode.offset + (fromNode.width, fromNode.height / 2)
end = toNode.offset + (0, toNode.height / 2)

```

### C. 꺾은선 중간점

```
midX = (start.x + end.x) / 2

```

### D. 라벨 중앙 위치

```
labelX = midX - labelWidth / 2
labelY = (start.y + end.y) / 2 - labelHeight / 2

```

---

## 참고 자료

- 포인터 입력 : [https://developer.android.com/jetpack/compose/gestures](https://developer.android.com/jetpack/compose/gestures)
    - **멀티터치 :** [https://developer.android.com/develop/ui/compose/touch-input/pointer-input/multi-touch?hl=ko](https://developer.android.com/develop/ui/compose/touch-input/pointer-input/multi-touch?hl=ko)
- Canvas API: [https://developer.android.com/jetpack/compose/graphics/draw/overview](https://developer.android.com/jetpack/compose/graphics/draw/overview)