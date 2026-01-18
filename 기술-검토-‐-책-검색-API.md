_서비스에 필수적으로 사용되는 책 검색 기능 제공을 위해 어떤 API를 사용할 것인지 분석합니다._

## 프로젝트의 요구사항

1. 인터넷 연결 시 책 정보를 검색할 수 있어야 함
2. 검색한 책을 하나 골라서 책 데이터를 저장할 수 있어야 함
    - 책 제목/표지/저자/출판사/페이지/ISBN
3. 메모 작성 시 페이지 정보를 필수로 작성해야 함
    - 책의 페이지 정보를 토대로 올바른 범위인지 검사해야 함

## API별 핵심 특징 비교

| 항목 | Naver | Kakao | 알라딘 |
|------|-------|-------|--------|
| **페이지 수** | ❌ | ❌ | ✅ (상세 조회) |
| **표지 해상도** | 최고 (400px+) | 보통(100px+) | 우수(200px) |
| **검색 정확도** | 우수 | 우수 | 보통 |
| **한국 도서 커버리지** | 넓음 | 넓음 | 넓음 |
| **호출 제한** | 25,000/일 | 30,000/일 | 5,000/일 |
| **필수 인증** | Client ID/Secret | REST API Key | TTBKey |

## 요구사항 충족도 분석

### 단일 API로는 요구사항 충족 불가

- 네이버/카카오: 검색 품질과 표지는 우수하나 페이지 정보 미제공
- 알라딘: 페이지 정보는 제공하나 검색 품질과 표지 품질이 상대적으로 낮음
- 따라서 여러 API를 사용하기로 결정

1. Naver API로 검색
   - 검색 결과 표시 (고해상도 표지)
2. 사용자가 책 선택 → 알라딘 API로 상세 조회
   - ISBN으로 `bookinfo.itemPage`(=페이지 수) 획득
3. 최종 데이터 저장
   - 제목/표지/저자/출판사: 네이버 API의 데이터를 사용
   - 페이지: 알라딘 API의 데이터를 사용
   - ISBN: 공통

## 응답 데이터 구조

- 자세한 응답 결과는 제목에 연동한 Discussions 문서를 참고 바랍니다.

### [네이버 책 검색 API](https://github.com/boostcampwm2025/and03-boostcamp/discussions/12)

```json
{
  "items": [
    {
      "title": "인간 실격",
      "image": "https://shopping-phinf.pstatic.net/...",
      "author": "다자이 오사무",
      "publisher": "민음사",
      "isbn": "9788937461033"
    }
  ]
}
```

- 특징: 고해상도 표지, 검색 결과의 정확도가 높음, 페이지 정보 없음

### [카카오 - 다음 책 검색 API](https://github.com/boostcampwm2025/and03-boostcamp/discussions/10)

```json
{
  "documents": [
    {
      "title": "인간 실격",
      "authors": ["다자이 오사무"],
      "publisher": "민음사",
      "thumbnail": "https://search1.kakaocdn.net/...",
      "isbn": "893746103X 9788937461033"
    }
  ]
}
```

- 특징: 네이버와 유사한 검색 결과의 정확도, 페이지 정보 없음

### [알라딘 API - 상품 검색](https://github.com/boostcampwm2025/and03-boostcamp/discussions/9)

```json
{
  "item": [
    {
      "title": "인간 실격",
      "author": "다자이 오사무 지음, 김소영 옮김",
      "publisher": "더클래식",
      "isbn13": "9791164458301",
      "cover": "https://image.aladin.co.kr/product/..."
    }
  ]
}
```

- 특징: 검색 결과에 책보다는 굿즈에 가까운 결과가 포함되어 있음, 페이지 정보 없음

### [알라딘 API - 상품 조회](https://github.com/boostcampwm2025/and03-boostcamp/discussions/54)

```json
{
  "item": [
    {
      "isbn13": "9791163036739",
      "bookinfo": {
        "itemPage": 740
      }
    }
  ]
}
```

- 특징: 상품 검색에 추가 데이터를 포함하여 제공, 페이지 수 제공

## 최종 결과

- 검색 결과의 정확도와 선명한 책 표지 이미지를 제공하는 네이버 API를 검색 시 연동하기로 했습니다.
- 페이지 정보가 필요하므로 알라딘 API를 저장 시 연동하기로 했습니다.
    - 선택한 검색 결과의 ISBN을 토대로 API의 Query에 입력하여 가져올 수 있습니다.
