_API의 JSON 응답과 관련하여 발생한 문제를 정리합니다._

## #1. 책 정보 저장 기능 구현 시 발생한 문제

- 책의 페이지 정보를 가져오기 위해 알라딘 API를 연동했으나 JSON 역직렬화(객체화)가 되지 않는 문제가 있었습니다.<br>
(Could not deserialize object)

<img width="1000" alt="스크린샷 2026-02-02 050710" src="https://github.com/user-attachments/assets/47f28109-7e5e-4d04-a421-23ea98b1d52e" />
<br>
<br>

- 로그의 내용과 API 응답의 끝을 확인해보니 세미콜론 `;`이 있는 것을 확인했습니다.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/845a1f57-dc2a-4b6d-a68d-1618b3eacd6b" />

## #1. 문제의 원인 탐색

- [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259#section-2)에 따르면 JSON에서 파싱이 가능한 특수문자는 `[`, `]`, `{`, `}`, `,` `:` 이렇게 6가지가 전부였습니다.<br>
이를 `structural characters`라고 부릅니다.

<img width="551" height="320" alt="image" src="https://github.com/user-attachments/assets/ad58e928-cee6-4ad1-8947-ddb634fa0a2a" />
<br>
<br>

## #1. 문제 해결 과정

- JSON 역직렬화를 위해 해당 `;`을 없애야겠다고 생각했습니다.
- 응답을 String 타입으로 받은 다음에 제거하는 방법을 시도했습니다.

```kotlin
interface BookDetailApiService {
    @GET("ttb/api/ItemLookUp.aspx")
    suspend fun loadBookInfo(
        @Query("ItemId") itemId: String,
        @Query("ItemIdType") itemIdType: String = BookDetailApiValues.ITEM_ID_TYPE_ISBN13,
        @Query("Output") output: String = BookDetailApiValues.OUTPUT_METHOD_JSON
    ): String
}
```

- `ScalarsConverterFactory`를 활용하여 역직렬화되지 않은 String 형태로 응답을 받도록 하였습니다.
- [해당 API](https://square.github.io/retrofit/2.x/converter-scalars/retrofit2/converter/scalars/ScalarsConverterFactory.html)는 응답을 String 형태로 받을 수 있도록 합니다.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/6585d103-f545-4e45-bc17-0d7e10a7d2a9" />
<br>
<br>

- 이후 DataSource의 데이터를 불러오는 함수에서 문자열 조작 함수를 사용하여 `;`을 제거, Json의 역직렬화 함수를 사용하여 문제를 해결했습니다.

```kotlin
override suspend fun loadBookPage(itemId: String): BookLookUpResponse {
    val rawResponse = bookDetailApiService.loadBookInfo(itemId = itemId)

    val sanitizedResponse = rawResponse
        .trim()
        .removeSuffix(";")

    return json.decodeFromString(sanitizedResponse)
}
```