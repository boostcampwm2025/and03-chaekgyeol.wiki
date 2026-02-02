# Firestore 실시간 데이터 동기화

## 핵심 개념

**이전 화면에서 돌아왔을 때 자동으로 최신 데이터가 반영되는 이유**
→ `addSnapshotListener`가 Firestore의 변경사항을 실시간으로 감지하여 자동으로 Flow에 전달하기 때문

---

## 동작 원리

### 1. DataSource Layer

```kotlin
callbackFlow {
    val registration = db.collection("...")
        .addSnapshotListener { snapshot, e ->
            // Firestore 데이터 변경 시 자동 호출
            trySend(characters)  // Flow로 새 데이터 전송
        }

    awaitClose { registration.remove() }  // 메모리 누수 방지
}

```

**핵심 메커니즘:**

- `addSnapshotListener`: 서버 데이터 변경(추가/수정/삭제) 시마다 자동 실행
- `callbackFlow`: 콜백을 Flow로 변환하여 코루틴에서 사용 가능하게 함
- `trySend`: 변경된 데이터를 Flow 스트림에 전송
- `awaitClose`: Flow 종료 시 리스너 해제로 메모리 누수 방지

---

### 2. ViewModel Layer

```kotlin
viewModelScope.launch {
    bookRepository.getCharacters(userId, bookId)
        .collect { result ->
            // Flow에서 새 데이터 수신 시마다 호출
            _uiState.update {
                it.copy(characters = result.toUiModel())
            }
        }
}

```

**핵심 메커니즘:**

- `collect`: Flow에서 방출되는 데이터를 지속적으로 수집
- 리스너가 새 데이터를 감지하면 `collect` 블록이 자동 실행
- UI State가 업데이트되어 화면에 즉시 반영

---

## 실시간 동기화 흐름

```
Firestore 데이터 변경
    ↓
addSnapshotListener 감지
    ↓
trySend로 Flow에 데이터 전송
    ↓
collect에서 데이터 수신
    ↓
UI State 업데이트
    ↓
화면 자동 갱신

```

---

## 장점

1. **자동 동기화**: 수동으로 새로고침 불필요
2. **실시간성**: 서버 변경사항이 즉시 반영
3. **메모리 안전**: `awaitClose`로 리스너 정리
4. **반응형 UI**: Flow + StateFlow 조합으로 선언적 UI 구현