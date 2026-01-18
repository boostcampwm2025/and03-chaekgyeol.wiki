_서비스에 필수적으로 사용되는 책 검색 기능 제공을 위해 어떤 API를 사용할 것인지 분석합니다._

## 프로젝트의 요구사항

1. 인터넷 연결 시 책 정보를 검색할 수 있어야 함
2. 검색한 책을 하나 골라서 책 데이터를 저장할 수 있어야 함
    - 책 제목/표지/저자/출판사/페이지/ISBN
3. 메모 작성 시 페이지 정보를 필수로 작성해야 함
    - 책의 페이지 정보를 토대로 올바른 범위인지 검사해야 함

## [Naver Open API - 책 검색](https://github.com/boostcampwm2025/and03-boostcamp/discussions/12)

### 요청 형식

#### X-Naver-Client-Id(헤더)

- {애플리케이션 등록 시 발급받은 클라이언트 아이디 값}

#### X-Naver-Client-Secret(헤더)

- {애플리케이션 등록 시 발급받은 클라이언트 시크릿 값}

#### query(String)

- **필수 파라미터**
- 검색어 문자열
- UTF-8로 인코딩되어야 함

#### display(Integer)

- 한 번(=한 페이지)에 표시할 검색 결과 개수
- 1~100까지
- 10이 기본값

#### start(Integer)

- 검색 시작 위치
- 1~1000까지
- 1이 기본값
- 카카오와는 달리 현재 페이지를 지정하는 게 아니므로 무한 페이징 형태로 구현하기 어려워보입니다.
- 대신 UI로 페이지 수를 명시해서 유한 페이징 형태로 구현하는 건 가능할 것 같습니다.

#### sort(String)

- 검색 결과 정렬 방법
- sim: 정확도순으로 내림차순 정렬
- date: 출간일순으로 내림차순 정렬
- sim이 기본값

### 응답 결과

- `query`를 `인간 실격`으로 설정, 이외의 옵션은 지정하지 않고 요청을 보낸 결과입니다.
- `items` 배열에 페이지를 제외한 요구사항의 데이터들이 포함된 것을 확인할 수 있습니다.

```json
{
    "lastBuildDate": "Wed, 17 Dec 2025 03:05:54 +0900",
    "total": 128,
    "start": 1,
    "display": 10,
    "items": [
        {
            "title": "인간 실격",
            "link": "https://search.shopping.naver.com/book/catalog/32473290161",
            "image": "https://shopping-phinf.pstatic.net/main_3247329/32473290161.20230530083507.jpg",
            "author": "다자이 오사무",
            "discount": "8100",
            "publisher": "민음사",
            "pubdate": "20120410",
            "isbn": "9788937461033",
            "description": "청춘의 한 시기를 통과 의례처럼 거쳐야 하는 일본 데카당스 문학의 대표작\n\n오직 순수함만을 갈망하던 여린 심성의 한 젊은이가 인간들의 위선과 잔인함에 의해 파멸되어 가는 과정을 그린 소설.1948년 서른아홉의 나이로 요절하여 일본 사회에 큰 파장을 남긴 일본 현대 문학의 대표적 작가 다자이 오사무의 작품이다. 어떻게든 사회에 융화되고자 애쓰고, 순수한 것, 더럽혀지지 않은 것에 꿈을 의탁하고, 인간에 대한 구애를 시도하던 주인공이 결국 모든 것에 배반당하고 인간 실격자가 되어가는 패배의 기록을 통해 현대 사회를 예리한 고발하고 있다. 함께 실린 '직소'에서는 유다의 인간적인 측면을 저자만의 독특한 시선으로 새로이 조명하고 있다."
        },
        {
            "title": "인간 실격 (무진기행 김승옥 작가 추천! 스타 라이브러리 클래식)",
            "link": "https://search.shopping.naver.com/book/catalog/56468374834",
            "image": "https://shopping-phinf.pstatic.net/main_5646837/56468374834.20250829092944.jpg",
            "author": "다자이 오사무",
            "discount": "7920",
            "publisher": "스타북스",
            "pubdate": "20250905",
            "isbn": "9791157957811",
            "description": "전 세계를 대표하는 신문들이 앞 다투어 보도한 최고의 소설\n20대가 빠져드는 어휘와 문장으로 읽을수록 더 읽고 싶은 책\n\n청년문학으로 젊은이들이 열광한 《인간 실격》을 김승옥 작가는 “진짜 사랑으로 젊은이들을 매료시키고 자유로움과 다채로움이 근간을 이룬다.”고 했다. 뉴욕 타임스는 “인간의 나약함을 표현한 작가 중에서 가장 뛰어난 작가다.”라고 평가를 했다. 다자이 오사무는 일본 젊은이들의 열렬한 지지와 함께 우리나라에서도 가장 인기 있는 작가로 꼽히는 일본의 현대 문학을 대표하는 무라카미 하루키와 요시모토 바나나 등의 작가들이 자신이 가장 존경하는 일본 작가로 다자이 오사무를 꼽고 있다는 사실이다.\n5번의 시도 끝에 결국 자살로 생을 마감한 다자이 오사무의 ’인간 실격’은 그의 인생과 소설이 구분하기 힘들 정도로 닮아있다. 따라서 이 책은 일본의 근대 문학을 대표하는 다자이 오사무의 고독하고 소외된 현대인의 모습을 훌륭하게 그린 자전적 소설이나 다름없다. 그는 부유한 가정에서 자랐지만, 부모님의 사랑을 제대로 받지 못해 불안정한 심리 상태로 성장한다. 성인이 된 그는 자살을 시도하지만 실패하고, 점점 약물에 의존하게 된다. 그러자 그를 걱정하던 사람들은 결핵 치료를 받는 것이라고 속이고는 그를 정신 병원에 입원시킨다.\n다자이 오사무는 이때의 경험을 바탕으로 ‘인간 실격’을 쓰게 된다. 이 소설의 주인공인 요조는 위선으로 가득한 인간 세상에 환멸을 느끼며 여러 차례 자살을 시도한다. 요조 역시 주변 사람들의 거짓에 속아 정신 병원에 입원하게 된다. 또한 작품의 비극적인 결말은 그가 선택한 삶의 끝과 같다. ‘삶의 기록’이라고도 할 수 있는 다자이 오사무의 이 소설은 영원한 청춘 문학이라는 평과 함께 많은 젊은이들을 매료시켰으며, 출간 이후 지금까지 현대인들의 상실감을 대변하며 꾸준히 사랑받고 있다. 또한 영화, 드라마, 연극 등으로 제작되며 많은 사랑을 받고 있으며 세계적으로 인기가 더해가고 있다."
        },
        {
            "title": "인간 실격",
            "link": "https://search.shopping.naver.com/book/catalog/56231205375",
            "image": "https://shopping-phinf.pstatic.net/main_5623120/56231205375.20250814071432.jpg",
            "author": "다자이 오사무",
            "discount": "12420",
            "publisher": "열린문학",
            "pubdate": "20250815",
            "isbn": "9791171420889",
            "description": "“나는 인간으로서 실격이다.”\n절망 끝에서 쓰는 마지막 고백, \n그 누구보다 인간적이었던 한 남자의 기록\n\n다자이 오사무의 『인간 실격』은 자전적 고백의 형태를 띤 소설로, 인간으로서의 존엄을 상실한 한 인물의 붕괴 과정을 통해 인간 존재의 근원적 외로움과 불안, 그리고 자기혐오를 정면으로 응시한다. 주인공 요조는 타인의 시선을 끊임없이 의식하며 살아가지만, 그 시선을 견딜 수 없어 '익살'이라는 가면을 쓰고 살아간다. 그러나 그 가면조차 점점 벗겨지며, 그는 사회와 자신 모두에게서 철저히 소외되고 파괴되어 간다\n요조는 자신이 ‘인간으로서 실격’이라 느끼며, 자신조차 감당하지 못할 정도로 무너져간다. 그의 고백은 개인의 나약함이나 일탈이 아니라, 오히려 너무나도 인간적인 고통과 두려움에서 비롯된 것이다. 겉으로는 사회 부적응자로 보일지라도, 그 내면에는 누구보다 섬세하고 예민한 감정이 도사리고 있으며, 그것이 오히려 그를 이 시대의 가장 인간적인 인물로 만든다.\n인간 실격은 단순한 패배자의 기록이 아니다. 그것은 삶의 진실에 너무 가까이 다가가 버린 한 인간의 초상화이며, 세상이 요구하는 ‘정상’의 모습에 끝내 자신을 맞추지 못한 이의 비극이다. 이 작품은 읽는 이로 하여금, 나의 내면 깊은 곳에도 숨어 있는 ‘요조’를 마주하게 만든다."
        },
        {
            "title": "인간 실격",
            "link": "https://search.shopping.naver.com/book/catalog/55887076681",
            "image": "https://shopping-phinf.pstatic.net/main_5588707/55887076681.20250722083638.jpg",
            "author": "다자이 오사무",
            "discount": "11520",
            "publisher": "저녁달",
            "pubdate": "20250730",
            "isbn": "9791189217648",
            "description": "대한민국 대표 인지심리학자 김경일 교수 해설 수록\n심리학자의 눈으로 다시 읽는 『인간 실격』\n\n2025년 대한민국 청년들의 내면을 꿰뚫는 소설\n현대인의 불안과 고립 심리를 예리하게 파고들다!\n\n전 세계 독자를 사로잡은 고전을 심리학자의 해석으로 새롭게 소개하는 〈저녁달 클래식〉 시리즈의 세 번째 책 『인간 실격』이 출간됐다. 『인간 실격』은 1948년 일본 작가 다자이 오사무가 발표한 자전적 소설로, 인간 존재에 대한 깊은 고뇌와 소외, 자기부정과 혐오의 심리를 섬세하게 그려낸 작품이다. 무너져가는 주인공의 내면을 통해 전후 일본 사회의 불안과 정체성의 혼란을 비추며, 냉소적이면서도 처절하게 고백하는 듯한 문장으로 수많은 독자의 공감을 얻었다. 발표 이후 일본 문학사에서 가장 널리 읽히는 작품 중 하나로 자리 잡았으며, 오늘날까지도 인간 본성에 대한 질문을 던지는 고전으로 평가받고 있다.\n\n저녁달 클래식 003 『인간 실격』에는 대한민국 대표 심리학자 김경일 교수의 해설을 특별 수록했다. 김경일 교수는 주인공 요조의 생각과 행동을 가면, 회피 애착, 심리적 퇴장, 정서적 고립 등의 심리학 개념을 통해 분석하여, 새로운 시각으로 고전 소설을 읽고 이해하며 사유하도록 돕는다. 심리학자의 시선으로 꼼꼼히 파헤치며 읽는 『인간 실격』은 오늘날의 사회와 우리 자신을 돌아보게 하는 특별한 고전 독서 경험을 선사한다. 저녁달 클래식과 함께 깊이 있는 독서의 기쁨을 누려보자.\n\n▶ 줄거리\n일본의 한 청년, 요조는 어릴 때부터 타인과 진심으로 소통하지 못한 채, ‘광대 짓’으로 자신을 꾸며내어 익살스럽고 유쾌한 모습으로 살아간다. 그 내면에는 깊은 불안과 자기혐오가 자리 잡고 있지만, 사람들과 어울리기 위해 끊임없이 가면을 쓰고 살아간다. 요조는 점점 술, 여자, 약물에 의지하며 점점 더 삶의 중심에서 멀어지고, 인간 사회 속에서 그 자격을 상실해간다. 그는 스스로를 ‘인간 실격’이라 규정하고 이내 무너져간다. 내면의 깊은 고통을 가면 아래에 숨긴 채 살아가는 요조의 모습을 통해 인간 존재의 불안과 허무, 사회 부적응이라는 주제를 날카롭고도 섬세하게 그려낸 다자이 오사무의 자전적 소설."
        },
        {
            "title": "인간 실격",
            "link": "https://search.shopping.naver.com/book/catalog/55448762928",
            "image": "https://shopping-phinf.pstatic.net/main_5544876/55448762928.20250624105934.jpg",
            "author": "다자이 오사무",
            "discount": "8100",
            "publisher": "문학동네",
            "pubdate": "20250623",
            "isbn": "9791141602383",
            "description": "다섯번째 자살 시도로 끝내 세상을 등진\n‘일본의 천재 작가’이자 ‘영원한 청춘 문학의 작가’\n다자이 오사무가 마지막으로 완성한 대표작\n\n지금으로부터 77년 전인 1948년 6월 13일, 도쿄 미타카를 흐르는 강 다마가와조스이玉川上水에 애인과 함께 뛰어들어 자살한 일본 근대문학의 대표 작가 다자이 오사무(1909~1948). 공교롭게도 그의 시신은, 살아 있었다면 서른아홉 살 생일을 맞이했을 6월 19일에 수습되었다. 평생에 걸쳐 자살을 거듭 시도했으나 번번이 실패하다 기어이 목적을 달성한 그가, 목숨을 끊기 전 마지막으로 완성해 문예지 『전망』에 연재하고 있던 작품이 바로 『인간 실격』이다.\n소설가로 짐작되는 화자의 서문과 후기, 그리고 오바 요조라는 청년이 쓴 수기 세 편으로 구성된 『인간 실격』은 소설가가 우연히 보게 된 ‘기괴한’ 사진 석 장 속 인물, 즉 스물일곱의 모르핀중독자 요조가 거쳐온 삶의 각 시기를 암시하며 시작된다. 점점 나락에 빠져들며 주저앉게 되는 주인공 요조의 행적이 다자이 오사무의 생애와 두루 겹치는데다 의미심장한 자기 고백으로 이루어져 일종의 ‘유서’처럼 읽혀온 이 자전적 소설은  작가의 비극적 죽음과 맞물려 커다란 반향을 불러일으켰다. 전후 일본에서 젊은 시절 홍역처럼 앓기 마련인 ‘청춘의 문학’으로 자리잡은 『인간 실격』은 지금도 마르지 않는 영감의 원천이 되어 영화, 만화, 애니메이션으로 변주되며 새로운 독자를 끌어모으고 있다. 문학동네는 우울과 파멸의 작가라는 이미지가 강했던 다자이의 밝고 유쾌한 면모를 보여주는 소설집 『쓰가루·석별·옛날이야기』를 출간한 데 이어, 그의 마지막 완성작이자 명실상부한 대표작 『인간 실격』을 홍은주 번역가의 치밀하고 섬세한 번역으로 선보인다. 위선과 가식으로 가득한 세상과 불화하며 소외되어 파멸해간 주인공 오바 요조. 인간의 근원적 고독과 수치심을 일깨우며 폐부를 찌르는 그의 말 한마디 한마디는 타인과 소통하며 살아가는 데 여전히 어려움을 느끼는 지금 우리에게도 생생한 공감을 불러일으킬 것이다."
        },
        {
            "title": "인간 실격",
            "link": "https://search.shopping.naver.com/book/catalog/55714271929",
            "image": "https://shopping-phinf.pstatic.net/main_5571427/55714271929.20250710101819.jpg",
            "author": "다자이 오사무",
            "discount": "8100",
            "publisher": "그린비",
            "pubdate": "20250710",
            "isbn": "9791194513261",
            "description": "〈그린비 도슨트 세계문학〉은 철학과 인문학의 시각을 빌려 세계문학의 고전을 읽었다. 하여 저마다의 읽기가 수없이 많은 갈래를 만들고, 거기서 수없이 많은 세계가 생길 수 있도록, 그래서 우리의 세계가 단지 밈으로 축소되지 않도록 〈그린비 도슨트 세계문학〉이 손 내민 것이다. 물론 이것은 단지 하나의 문일 뿐이다. 그 문턱을 넘을 수 있도록 도와줄 도슨트가 내미는 손을 독자는 이제 잡으면 된다. \n\n〈그린비 도슨트 세계문학〉 여덟 번째 권으로 출간된 다자이 오사무의 『인간 실격』에서 도슨트 서영채는 모든 사람이 예외없이 한 번은 감당해야 할 생존의 실패를 이야기한다. 다자이 오사무의 삶과 문학은 그 자체가 실패의 기록, 즉 능력주의의 신 앞에서 멋지게 나가떨어진 이야기라는 것이다. 실패를 향한 노력, 실패를 향한 능력주의의 결과물인 다자이 오사무의 역설적인 글 속에서 우리가 똑바로 보아야 할 것은, 그가 죽음 충동을 뚫고서 기록해 낸 ‘있는 그대로의 인간과 인간 삶의 맨살’이다."
        },
        {
            "title": "인간 실격",
            "link": "https://search.shopping.naver.com/book/catalog/54255877185",
            "image": "https://shopping-phinf.pstatic.net/main_5425587/54255877185.20250419092049.jpg",
            "author": "다자이 오사무",
            "discount": "7200",
            "publisher": "문예출판사",
            "pubdate": "20250428",
            "isbn": "9788931024838",
            "description": "“겁쟁이는 행복조차 두려워하는 법입니다. \n행복에 상처 입을 수도 있는 겁니다.”\n일본 문학의 대체 불가한 작가 \n다자이 오사무의 대표작\n\n방황하고 고뇌하는 청춘의 초상\n작가의 일생을 지배한 상실과 소외, 번뇌가 여실히 담긴\n다자이 오사무 생의 걸작\n\n󰠏문예평론가·다자이 오사무 연구자, 오쿠노 다케오의 작품 해설 수록\n\n다자이 오사무의 대표작 《인간 실격》은 나쓰메 소세키의 《마음》과 더불어 일본 근대문학의 양대 소설로 평가받으며 초판을 출간한 신초샤의 문고본만 누계 670만 부 이상 판매되었고, 현재까지 1,200만 부 이상 판매되었다. 수차례의 자살 시도 끝에 39세의 젊은 나이에 스스로 생을 마감한 다자이 오사무. 그의 유작이자 대표작인 《인간 실격》에는 작가의 일생을 지배한 상실감과 소외감, 번뇌가 여실히 담겨 있다. \n\n인간을 두려워하고 세상에 조화하지 못하는 한 고독한 젊은이의 혼란과 방황, 좌절과 파멸을 그린 이 작품은 2차 세계대전 패배 이후 우울과 불안에 빠져 있던 일본의 젊은이들에게 큰 공감을 일으켰다. 다자이 문학 연구의 권위자이자 문예평론가인 오쿠노 다케오는 “패전 후 혼란한 시기를 우리는 다자이 오사무라는 한 사람에게 의지해 버텼다. \n\n그는 청춘과 떼어 놓을 수 없는 존재다”라고 평했고, 《뉴욕 타임스》는 “인간의 나약함을 다자이 오사무만큼 잘 그려내는 작가는 드물다”라며 찬사를 보냈다. 주인공 요조를 통해 드러나는 여리고 예민한 감수성으로 인간 실존과 관계를 성찰하고 부조리와 폭력적인 현실 속에서 좌절하는 불안한 청년의 모습, 지독한 방황 속에서도 끊임없이 순수와 믿음을 희구하며 인간과 세상에 구애하는 한 인간의 처절한 고백은 70여 년이 흐른 지금도 수많은 독자의 가슴에 여전히 깊은 울림을 준다."
        },
        {
            "title": "인간 실격",
            "link": "https://search.shopping.naver.com/book/catalog/49946757631",
            "image": "https://shopping-phinf.pstatic.net/main_4994675/49946757631.20240827082741.jpg",
            "author": "다자이 오사무",
            "discount": "19800",
            "publisher": "b",
            "pubdate": "20240826",
            "isbn": "9791187036463",
            "description": "도서출판 b에서 한국어판으로는 처음으로 출간된 「다자이 오사무 전집」(전 10권)이 더욱 섬세하게 다듬어져서 고급 양장본으로 재탄생했다. \n\n전집 제9권은 〈인간 실격〉이다. 「인간 실격」, 「굿바이」 등 15편의 작품이 수록되었다. 제9권은 다자이가 생애 마지막 순간에 무엇을 보고 느끼며 글을 써내려 갔는지 시기순으로 훑어볼 수 있도록 구성되어 있다. \n\n표제작 「인간 실격」은 다자이 오사무의 대표작으로 국내에 가장 많이 번역된 작품이기도 하다. 「인간 실격」은 다자이가 죽기 한 달 전 탈고하는데 다자이의 자전적 면모가 고스란히 담긴 작품이라고 해도 좋을 것이다. 이즈음 폐결핵이 도지고 불면증도 심해 건강이 매우 악화되었음에도, 이 작품에 대한 오랜 염원이 있었기에 광기 어린 의지로 집필에 매달렸다. \n\n주인공 오바 요조는 초기작 「어릿광대의 꽃」(전집 1권 수록)과 마찬가지로 자신을 모델로 한 것이기에 더욱 애착이 있었을 터다. 그러나 「인간 실격」 속 요조의 인생은 사실과 허구, 혹은 누군가에게서 전해 들은 이야기 등이 얽히고설킨 ‘구성된 삶’으로, 다자이의 실제 경험과는 차이가 있다. 1948년 6월 13일 강으로 뛰어든 다자이는 「인간 실격」에 대한 독자들의 반응을 알지 못한 채 세상을 떠난다."
        },
        {
            "title": "인간 실격",
            "link": "https://search.shopping.naver.com/book/catalog/49316492619",
            "image": "https://shopping-phinf.pstatic.net/main_4931649/49316492619.20240723090810.jpg",
            "author": "다자이 오사무",
            "discount": "9000",
            "publisher": "올리버",
            "pubdate": "20240729",
            "isbn": "9791193130810",
            "description": "반전 없이 절망으로 치닫는 데카당스 문학의 걸작\n위선과 가식의 가면을 쓰고 세상을 살아가는 우리를 비추다!\n\n“인간, 실격.\n이제 저는 완전히 인간이 아니게 되었습니다.”\n\n석 장의 사진 속에 박혀 있는 그는 하나 같이 불가사의한 느낌을 주는, 한 번도 본 적 없는 괴이한 남자다. 그 남자, 요조는 이질적 기질의 소유자로, 어릴 적부터 뭔가 다른 자신을 들여다보며 날마다 혼란스러워한다. 남들과 다른 그 무엇 때문에 커지는 소외감, 단절감에서 벗어나고자 그는 무던히 애쓴다. 이를 위해 그가 선택한 행위는 광대 짓이다. 그는 유머와 냉소의 가면을 뒤집어쓴 채 그렇게 자신의 진짜 모습을 숨긴다. 그가 ‘남부끄러운 적이 많은 일생었습니다’라고 고백하는 이유다. 그는 날이 갈수록 인간을 두려워하고 인간 무리에 좀처럼 적응하지 못한 채 혼란과 좌절 속에서 방황한다. 그는 술, 담배, 매춘부에 의지하다가 급기야 자살 시도를 하고 약물에도 손을 대며 자꾸만 파멸적인 삶으로 자신을 내몬다. 결국 정신 병원에 갇히면서 그는 스스로 체념한다. ‘인간, 실격. 이제 저는 완전히 인간이 아니게 되었습니다’라고. 수개월의 입원생활 후 그는 진정한 폐인이 된 채로, 인생에는 불행도 행복도 없으며 모든 것은 단지 지나갈 뿐이라고 말하면서 마흔 살 이상으로 보이는 자신의 스물일곱 인생 이야기를 마친다. 훗날 그의 이야기 속 마담으로 추정되는 여자는 그를 순수하고 자상한, 하나님처럼 착한 아이였다고 회상한다. \n이야기 속에서 시종일관 ‘인간의 세상살이’라는 걸 통 이해하지 못한 채 겉돌기만 하는 그의 모습이 낯설면서도 낯설지 않은 이유는 위선과 가식의 가면을 쓰고 세상을 살아가는 우리 모습이 어쩔 수 없이 겹쳐 보이기 때문 아닐까."
        },
        {
            "title": "인간실격",
            "link": "https://search.shopping.naver.com/book/catalog/54783875478",
            "image": "https://shopping-phinf.pstatic.net/main_5478387/54783875478.20250515065537.jpg",
            "author": "",
            "discount": "8700",
            "publisher": "퍼플",
            "pubdate": "20250509",
            "isbn": "9788924155563",
            "description": "다자이 오사무의 『인간 실격』은 인간 존재의 본질, 사회와의 부조화, 자아의 붕괴를 압도적인 문체와 함께 파고든 일본 근대문학의 걸작이다. 이 작품은 주인공 요조의 수기&#40;手記&#41;를 중심으로 구성되며, 말미에는 이를 읽는 제3자의 회고가 삽입되어, 마치 실재했던 한 인물의 자취를 추적하는 듯한 리얼리티를 보여준다."
        }
    ]
}
```

### 요청 제한

- 일일 무료 허용 건수가 25,000건입니다.
- 무료로도 충분히 사용이 가능하다고 판단됩니다.

### 이외의 특징

- POSTMAN의 응답에서 확인 가능했던 링크를 통해 thumbnail 프로퍼티의 이미지를 열람하거나 저장할 수 있었습니다.
- 이미지 크기는 제각기 달랐으나 대체로 가로가 400px 이상임을 확인했습니다.

<img width="889" height="727" alt="스크린샷 2025-12-17 032529" src="https://github.com/user-attachments/assets/ce422c6a-df70-4d84-a247-5539b169cf9f" />
<img width="952" height="697" alt="스크린샷 2025-12-17 032808" src="https://github.com/user-attachments/assets/9fc240c0-185a-4a5b-aa0d-619d23fc8619" />
<img width="949" height="735" alt="스크린샷 2025-12-17 032823" src="https://github.com/user-attachments/assets/90639555-0dac-43fd-b440-f16b5dd73810" />

## [Kakao Daum 검색 - 책 검색](https://github.com/boostcampwm2025/and03-boostcamp/discussions/10)

### 요청 형식

#### Authorization(헤더)

- KakaoAK ${REST_API_KEY}
- 사전에 등록한 앱의 플랫폼 키 중 REST API 키를 입력한 값

#### query(String)

- **필수 파라미터**
- 검색을 원하는 질의어
- 제목, ISBN, 출판사, 인명을 토대로 검색할 수 있음

#### sort(String)

- 결과 문서 정렬 방식
- 정확도순 또는 발간일순으로 정렬 가능
- 정확도순이 기본값

#### page(Integer)

- 결과 페이지 번호
- 1~50까지
- 1이 기본값

#### size(Integer)

- 한 페이지에 포함할 문서(결과) 수
- 1~50까지
- 10이 기본값

#### target(String)

- 검색 필드를 제한하는 값

|값|설명|
|:--:|:--:|
|title|제목|
|isbn|ISBN|
|publisher|출판사|
|person|인명|

### 응답 결과

- JSON 형태 고정입니다.
- query 이외의 파라미터를 지정하지 않았기에 1페이지(=10개 문서) 분량의 응답을 받았습니다.

```json
{
    "documents": [
        {
            "authors": [
                "다자이 오사무"
            ],
            "contents": "오직 순수함만을 갈망하던 여린 심성의 한 젊은이가 인간들의 위선과 잔인함에 의해 파멸되어 가는 과정을 그린 소설.1948년 서른아홉의 나이로 요절하여 일본 사회에 큰 파장을 남긴 일본 현대 문학의 대표적 작가 다자이 오사무의 작품이다. 어떻게든 사회에 융화되고자 애쓰고, 순수한 것, 더럽혀지지 않은 것에 꿈을 의탁하고, 인간에 대한 구애를 시도하던 주인공이 결국 모든 것에 배반당하고 인간 실격자가 되어가는 패배의 기록을 통해 현대 사회를 예리한",
            "datetime": "2012-04-10T00:00:00.000+09:00",
            "isbn": "893746103X 9788937461033",
            "price": 9000,
            "publisher": "민음사",
            "sale_price": 8100,
            "status": "정상판매",
            "thumbnail": "https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F540869%3Ftimestamp%3D20251203111028",
            "title": "인간 실격",
            "translators": [
                "김춘미"
            ],
            "url": "https://search.daum.net/search?w=bookpage&bookId=540869&q=%EC%9D%B8%EA%B0%84+%EC%8B%A4%EA%B2%A9"
        },
        {
            "authors": [
                "다자이 오사무"
            ],
            "contents": "일본 데카당스 문학의 대표 작가 다자이 오사무가 그린 이 시대 인간들의 위선과 잔혹성의 초상《인간 실격》  다자이오사무의 대표작 《인간 실격》은 사회에 대한 불안이 팽배한 시대에 꽃핀 작품이다. 작가의 자전적 소설로 알려진 이 작품은 다자이 오사무의 수기 형식을 빌려 마치 작가 자신의 삶을 고백하듯 이야기한다. ‘나’라는 화자가 서술하는 서문과 후기, 작품의 주인공 요조가 쓴 세 개의 수기로 구성되어 인간, 사회와의 모든 통로를 웃음으로 감춰 버린 한",
            "datetime": "2021-09-10T00:00:00.000+09:00",
            "isbn": "1164455265 9791164455263",
            "price": 2990,
            "publisher": "더스토리",
            "sale_price": 2690,
            "status": "정상판매",
            "thumbnail": "https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F5829493%3Ftimestamp%3D20251128144059",
            "title": "인간 실격(초판본)(1948년 오리지널 초판본 표지디자인)",
            "translators": [
                "김소영"
            ],
            "url": "https://search.daum.net/search?w=bookpage&bookId=5829493&q=%EC%9D%B8%EA%B0%84+%EC%8B%A4%EA%B2%A9%28%EC%B4%88%ED%8C%90%EB%B3%B8%29%281948%EB%85%84+%EC%98%A4%EB%A6%AC%EC%A7%80%EB%84%90+%EC%B4%88%ED%8C%90%EB%B3%B8+%ED%91%9C%EC%A7%80%EB%94%94%EC%9E%90%EC%9D%B8%29"
        },
        {
            "authors": [
                "다자이 오사무"
            ],
            "contents": "민음사 세계문학전집의 대표적 스테디셀러 가운데 하나인 다자이 오사무의 『인간 실격』이 단행본으로 첫선을 보인다. 『인간 실격』은 2004년 5월 처음 출간된 이후 독자들의 끊임없는 관심에 힘입어 2022년 5월 100쇄를 돌파했다. 단행본 『인간 실격』은 이를 기념한 특별판 양장본이다. 현재까지 일본에서 나쓰메 소세키의 『마음』과 더불어 가장 많이 판매된 소설인 『인간 실격』은 다자이 오사무 특유의 섬세하고 감각적인 문체, 도저한 비관주의와 자기 파멸",
            "datetime": "2022-06-03T00:00:00.000+09:00",
            "isbn": "8937455889 9788937455889",
            "price": 14000,
            "publisher": "민음사",
            "sale_price": 12600,
            "status": "정상판매",
            "thumbnail": "https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F6091377%3Ftimestamp%3D20230117224755",
            "title": "인간 실격(100쇄 기념 특별판)",
            "translators": [
                "김춘미"
            ],
            "url": "https://search.daum.net/search?w=bookpage&bookId=6091377&q=%EC%9D%B8%EA%B0%84+%EC%8B%A4%EA%B2%A9%28100%EC%87%84+%EA%B8%B0%EB%85%90+%ED%8A%B9%EB%B3%84%ED%8C%90%29"
        },
        {
            "authors": [
                "다자이 오사무"
            ],
            "contents": "20세기 일본을 사로잡은 데카당스 문학의 정점 다자이 오사무의 『인간실격』. 제2차 세계대전 이후 일본문학사에서 1천만 부나 판매된 저자의 대표적 소설집이다. 일본문학에서는 흔하지 않은 보편성과 국제성, 그리고 우리 영혼에 직접 말을 거는 신비한 매력을 지닌 소설을 읽어나가게 된다. 저자의 1933년부터 1948년까지 15년간의 짧지만 강렬한 작가 활동의 흐름도 파악할 수 있다. 특히 &lt;인간실격&gt;은 '오바 요조'라는 남자가 자신의 부끄러운 삶",
            "datetime": "2010-08-24T00:00:00.000+09:00",
            "isbn": "8952759664 9788952759665",
            "price": 9500,
            "publisher": "시공사",
            "sale_price": 8550,
            "status": "정상판매",
            "thumbnail": "https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F644791%3Ftimestamp%3D20220925172606",
            "title": "인간실격(세계문학의 숲 5)",
            "translators": [
                "양윤옥"
            ],
            "url": "https://search.daum.net/search?w=bookpage&bookId=644791&q=%EC%9D%B8%EA%B0%84%EC%8B%A4%EA%B2%A9%28%EC%84%B8%EA%B3%84%EB%AC%B8%ED%95%99%EC%9D%98+%EC%88%B2+5%29"
        },
        {
            "authors": [
                "다자이 오사무"
            ],
            "contents": "요조는 시골의 부잣집에서 태어난다. 너무 순수하여 세상에 잘 적응하지 못하고 인간 사회에서 속이면서도 조금의 상처도 받지 않고 살아가는 인간에 대해 공포를 느낀다. 이 세상에서의 허위와 속박에 반발하면서도 독립할 자신이 없어 파멸해 가는, 인간으로서 실격해 가는 과정을 수기 형식으로 그린 작품이다. 요조는 도쿄의 고등학교로 진학하고, 술, 담배, 매춘부, 전당포 좌익사상을 알게 되고 그것들이 일시적으로나마 기분을 달랠 수 있는 수단임을 알아 간다",
            "datetime": "2019-04-12T00:00:00.000+09:00",
            "isbn": "1164450182 9791164450183",
            "price": 4900,
            "publisher": "더클래식",
            "sale_price": 2610,
            "status": "정상판매",
            "thumbnail": "https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F4934033%3Ftimestamp%3D20250823121414",
            "title": "인간 실격",
            "translators": [
                "김소영"
            ],
            "url": "https://search.daum.net/search?w=bookpage&bookId=4934033&q=%EC%9D%B8%EA%B0%84+%EC%8B%A4%EA%B2%A9"
        },
        {
            "authors": [
                "다자이 오사무"
            ],
            "contents": "‘일본 데카당스 문학’을 대표하는 다자이 오사무  끝내 ‘인간다운 삶’을 찾지 못한 그의 ‘정신적 자화상’    1948년에 발표된 『인간 실격』은 20세기 일본 근대 문학을 대표하는 다자이 오사무의 자전적 소설이다. 다자이 오사무는 부유한 가정에서 자랐지만, 부모님의 사랑을 제대로 받지 못해 불안정한 심리 상태로 성장한다. 성인이 된 그는 자살을 시도하지만 실패하고, 점점 약물에 의존하게 된다. 그러자 그를 걱정하던 사람들은 결핵 치료를 받는 것이라고",
            "datetime": "2018-10-10T00:00:00.000+09:00",
            "isbn": "1189503085 9791189503086",
            "price": 5900,
            "publisher": "생각뿔",
            "sale_price": 5310,
            "status": "정상판매",
            "thumbnail": "https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F3782411%3Ftimestamp%3D20240601112924",
            "title": "인간 실격",
            "translators": [
                "안영준"
            ],
            "url": "https://search.daum.net/search?w=bookpage&bookId=3782411&q=%EC%9D%B8%EA%B0%84+%EC%8B%A4%EA%B2%A9"
        },
        {
            "authors": [
                "다자이 오사무"
            ],
            "contents": "『인간실격』전후 일본 문학사상 1천만 부의 판매고를 기록하고 있는 장편소설 &lt;인간실격&gt;과 일본 국어교과서에 실린 &lt;달려라 메로스&gt;를 비롯한 다자이 오사무의 대표작 모음집. 2010년 2월 인간실격 영화개봉 예정이라 독자들에게 더욱 가깝게 다가갈 것이다.",
            "datetime": "2010-02-25T00:00:00.000+09:00",
            "isbn": "8992729553 9788992729550",
            "price": 9800,
            "publisher": "느낌이있는책",
            "sale_price": 8820,
            "status": "정상판매",
            "thumbnail": "https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F1384620%3Ftimestamp%3D20240122194828",
            "title": "인간실격",
            "translators": [
                "전미옥"
            ],
            "url": "https://search.daum.net/search?w=bookpage&bookId=1384620&q=%EC%9D%B8%EA%B0%84%EC%8B%A4%EA%B2%A9"
        },
        {
            "authors": [
                "다자이 오사무"
            ],
            "contents": "다자이 오사무의 『인간 실격(미니북)』. 요조는 시골의 부잣집에서 태어난다. 너무 순수하여 세상에 잘 적응하지 못하고 인간 사회에서 속이면서도 조금의 상처도 받지 않고 살아가는 인간에 대해 공포를 느낀다. 이 세상에서의 허위와 속박에 반발하면서도 독립할 자신이 없어 파멸해 가는, 인간으로서 실격해 가는 과정을 수기 형식으로 그린 작품이다. 요조는 도쿄의 고등학교로 진학하고, 술, 담배, 매춘부, 전당포 좌익사상을 알게 되고 그것들이 일시적으로나마 기분",
            "datetime": "2017-05-01T00:00:00.000+09:00",
            "isbn": "1159034400 9791159034404",
            "price": 4900,
            "publisher": "더클래식",
            "sale_price": 4410,
            "status": "정상판매",
            "thumbnail": "https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F1586010%3Ftimestamp%3D20230829211848",
            "title": "인간 실격(미니북)",
            "translators": [
                "김소영"
            ],
            "url": "https://search.daum.net/search?w=bookpage&bookId=1586010&q=%EC%9D%B8%EA%B0%84+%EC%8B%A4%EA%B2%A9%28%EB%AF%B8%EB%8B%88%EB%B6%81%29"
        },
        {
            "authors": [
                "다자이 오사무"
            ],
            "contents": "함께 우리나라에서도 가장 인기있는 작가로 꼽히는 일본 현대 문학을 대표하는 무라카미 하루키와 요시모토 바나나 등의 작가들이 자신이 가장 존경하는 일본 작가로 그를 꼽고 있다는 사실이다. 자살로 생을 마감한 다자이 오사무의 ‘인간 실격’은 그의 인생과 소설이 구분하기 힘들 정도로 닮아있다. 따라서 이 책은 일본의 근대 문학을 대표하는 다자이 오사무의 고독하고 소외된 현대인의 모습을 훌륭하게 그린 자전적 소설이나 다름없다. 그는 부유한 가정에서 자랐지만, 부모",
            "datetime": "2021-12-10T00:00:00.000+09:00",
            "isbn": "1157956203 9791157956203",
            "price": 10000,
            "publisher": "스타북스",
            "sale_price": 9000,
            "status": "정상판매",
            "thumbnail": "https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F5911130%3Ftimestamp%3D20250614144532",
            "title": "인간 실격",
            "translators": [
                "신동운"
            ],
            "url": "https://search.daum.net/search?w=bookpage&bookId=5911130&q=%EC%9D%B8%EA%B0%84+%EC%8B%A4%EA%B2%A9"
        },
        {
            "authors": [
                "다자이 오사무"
            ],
            "contents": "위트 있게 담아낸 표지로 실용성과 시각적 즐거움을 함께 전한다.  「Seoul Metro Line」 2호선은 1948년 서른아홉의 나이로 요절하여 일본 사회에 큰 파장을 남긴 일본 현대 문학의 대표적 작가 다자이 오사무의 『인간 실격』으로, 오직 순수함만을 갈망하던 여린 심성의 한 젊은이가 인간들의 위선과 잔인함에 의해 파멸되어 가는 과정을 그린 작품이다. 어떻게든 사회에 융화되고자 애쓰고, 순수한 것, 더럽혀지지 않은 것에 꿈을 의탁하고, 인간에 대한 구애",
            "datetime": "2018-08-28T00:00:00.000+09:00",
            "isbn": "8937438844 9788937438844",
            "price": 9800,
            "publisher": "민음사",
            "sale_price": 9800,
            "status": "정상판매",
            "thumbnail": "https://search1.kakaocdn.net/thumb/R120x174.q85/?fname=http%3A%2F%2Ft1.daumcdn.net%2Flbook%2Fimage%2F3750570%3Ftimestamp%3D20220422161129",
            "title": "인간 실격(Seoul Metro Line 2)",
            "translators": [
                "김춘미"
            ],
            "url": "https://search.daum.net/search?w=bookpage&bookId=3750570&q=%EC%9D%B8%EA%B0%84+%EC%8B%A4%EA%B2%A9%28Seoul+Metro+Line+2%29"
        }
    ],
    "meta": {
        "is_end": false,
        "pageable_count": 179,
        "total_count": 179
    }
}
```

### 요청 제한

- 일일 제공 쿼터가 30,000건, 월간 제공 쿼터는 3,000,000건입니다.

### 이외의 특징

## [알라딘 Open API - 상품 검색](https://github.com/boostcampwm2025/and03-boostcamp/discussions/9)

### 요청 형식

#### TTBKey(문자열)

- **필수 파라미터**
- API 사용을 위해 부여받은 TTBKey 값

#### Query(문자열)

- **필수 파라미터**
- 검색어

#### QueryType

- 검색어 종류

| 값                 | 설명      |
| ----------------- | ------- |
| **Keyword (기본값)** | 제목 + 저자 |
| Title             | 제목 검색   |
| Author            | 저자 검색   |
| Publisher         | 출판사 검색  |

#### Start (검색 시작 페이지)

- 검색 결과의 시작 위치
- 1 이상의 양의 정수
- 기본값: 1

#### MaxResults (페이지당 결과 수)

- 한 페이지에 출력할 최대 검색 결과 수
- 1 ~ 100 사이의 양의 정수
- 기본값: 10

#### Cover (표지 이미지 크기)

- 반환받을 책 표지 이미지 크기를 설정할 수 있습니다.

| 값             | 설명              |
| ------------- | --------------- |
| Big           | 큰 크기 (200px)    |
| MidBig        | 중간 큰 크기 (150px) |
| **Mid (기본값)** | 중간 크기 (85px)    |
| Small         | 작은 크기 (75px)    |
| Mini          | 매우 작은 크기 (65px) |
| None          | 이미지 없음          |


#### CategoryId (카테고리 필터)

- 특정 분야로 검색 결과 제한
- 양의 정수
- 기본값: 0 (전체)
- 알라딘 분야의 카테고리 ID를 사용합니다.

### 응답 결과

- 책의 카테고리가 타 플랫폼에 비해 상세히 분류되어 있고, 판매가나 회원 리뷰 평점 등의 다양한 데이터를 제공합니다.
- 응답 중에 책보다는 굿즈에 가깝지만 책으로 분류되어 있는 검색 결과가 포함되어 있습니다.
- 응답 끝에 세미콜론이 붙어 있어 직렬화 전에 제거가 필요합니다.

```json
{
    "version": "20070901",
    "title": "알라딘 검색결과 - 인간 실격",
    "link": "http://www.aladin.co.kr/search/wsearchresult.aspx?KeyWord=%c0%ce%b0%a3+%bd%c7%b0%dd&amp;SearchTarget=book",
    "pubDate": "Tue, 16 Dec 2025 02:08:59 GMT",
    "imageUrl": "http://www.aladin.co.kr/ucl_editor/img_secur/header/2010/logo.jpg",
    "totalResults": 130,
    "startIndex": 1,
    "itemsPerPage": 10,
    "query": "인간 실격",
    "searchCategoryId": 0,
    "searchCategoryName": "전체",
    "item": [
        {
            "title": "인간 실격 (미니북)",
            "link": "https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=379295861&amp;copyPaper=1&amp;ttbkey=ttbchaheesun5311101001&amp;start=api",
            "author": "다자이 오사무 지음, 김소영 옮김",
            "pubDate": "2025-11-29",
            "description": "수기 형식으로 요조의 붕괴를 기록한 《인간 실격》은 익살을 가면 삼아 살아온 청년의 불안과 소외를 통해 인간 세상의 위선과 본성을 날카롭게 드러낸다.",
            "creator": "aladin",
            "isbn": "K042033330",
            "isbn13": "9791164458301",
            "itemId": 379295861,
            "priceSales": 4950,
            "priceStandard": 5500,
            "stockStatus": "",
            "mileage": 270,
            "cover": "https://image.aladin.co.kr/product/37929/58/coversum/k042033330_1.jpg",
            "categoryId": 50996,
            "categoryName": "국내도서>소설/시/희곡>일본소설>1950년대 이전 일본소설",
            "publisher": "더클래식",
            "customerReviewRank": 0
        },
        {
            "title": "초판본 인간 실격 (미니북) - 1948년 오리지널 초판본 표지디자인",
            "link": "https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=379282889&amp;copyPaper=1&amp;ttbkey=ttbchaheesun5311101001&amp;start=api",
            "author": "다자이 오사무 지음, 김소영 옮김",
            "pubDate": "2025-11-29",
            "description": "다자이오사무의 대표작 《인간 실격》은 사회에 대한 불안이 팽배한 시대에 꽃핀 작품이다. 작가의 자전적 소설로 알려진 이 작품은 다자이 오사무의 수기 형식을 빌려 마치 작가 자신의 삶을 고백하듯 이야기한다.",
            "creator": "aladin",
            "isbn": "K522033130",
            "isbn13": "9791164458219",
            "itemId": 379282889,
            "priceSales": 4950,
            "priceStandard": 5500,
            "stockStatus": "",
            "mileage": 270,
            "cover": "https://image.aladin.co.kr/product/37928/28/coversum/k522033130_1.jpg",
            "categoryId": 50996,
            "categoryName": "국내도서>소설/시/희곡>일본소설>1950년대 이전 일본소설",
            "publisher": "더스토리",
            "customerReviewRank": 0
        },
        {
            "title": "인간 실격 - 무진기행 김승옥 작가 추천!",
            "link": "https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=370853692&amp;copyPaper=1&amp;ttbkey=ttbchaheesun5311101001&amp;start=api",
            "author": "다자이 오사무 지음, 신동운 옮김",
            "pubDate": "2025-09-04",
            "description": "5번의 시도 끝에 결국 자살로 생을 마감한 다자이 오사무의 ’인간 실격’은 그의 인생과 소설이 구분하기 힘들 정도로 닮아있다. 따라서 이 책은 일본의 근대 문학을 대표하는 다자이 오사무의 고독하고 소외된 현대인의 모습을 훌륭하게 그린 자전적 소설이나 다름없다.",
            "creator": "aladin",
            "isbn": "K772030055",
            "isbn13": "9791157957811",
            "itemId": 370853692,
            "priceSales": 7920,
            "priceStandard": 8800,
            "stockStatus": "",
            "mileage": 440,
            "cover": "https://image.aladin.co.kr/product/37085/36/coversum/k772030055_1.jpg",
            "categoryId": 50996,
            "categoryName": "국내도서>소설/시/희곡>일본소설>1950년대 이전 일본소설",
            "publisher": "스타북스",
            "customerReviewRank": 10
        },
        {
            "title": "인간 실격 미니미니 키링북",
            "link": "https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=371728040&amp;copyPaper=1&amp;ttbkey=ttbchaheesun5311101001&amp;start=api",
            "author": "다자이 오사무 지음, 김소영 옮김",
            "pubDate": "2025-08-19",
            "description": "최신 무삭제 완역본으로 구성된 『인간실격』이 미니미니 키링북 형태로 재탄생했다. 또한 이 미니미니북은 pvc 커버 키링 형태로 제작되어 가방, 파우치, 열쇠 등에 달아 감성적인 포인트 아이템으로 활용 가능하다. 작은 책 속에서 매일 삶의 위로와 메시지를 얻을 수 있다는 점에서, 선물용으로도 추천한다.",
            "creator": "aladin",
            "isbn": "K842031679",
            "isbn13": "9791175240230",
            "itemId": 371728040,
            "priceSales": 6750,
            "priceStandard": 7500,
            "stockStatus": "",
            "mileage": 370,
            "cover": "https://image.aladin.co.kr/product/37172/80/coversum/k842031679_1.jpg",
            "categoryId": 50998,
            "categoryName": "국내도서>소설/시/희곡>일본소설>1950년대 이후 일본소설",
            "publisher": "더클래식",
            "customerReviewRank": 0
        },
        {
            "title": "초판본 인간 실격 미니미니 키링북 - 1948년 오리지널 초판본 표지디자인",
            "link": "https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=370256404&amp;copyPaper=1&amp;ttbkey=ttbchaheesun5311101001&amp;start=api",
            "author": "다자이 오사무 지음, 김소영 옮김",
            "pubDate": "2025-08-19",
            "description": "최신 무삭제 완역본으로 구성된 『초판본 인간실격』이 미니미니 키링북 형태로 재탄생했다. 또한 이 미니미니북은 pvc 커버 키링 형태로 제작되어 가방, 파우치, 열쇠 등에 달아 감성적인 포인트 아이템으로 활용 가능하다.",
            "creator": "aladin",
            "isbn": "K652030733",
            "isbn13": "9791175240216",
            "itemId": 370256404,
            "priceSales": 6750,
            "priceStandard": 7500,
            "stockStatus": "",
            "mileage": 370,
            "cover": "https://image.aladin.co.kr/product/37025/64/coversum/k652030733_1.jpg",
            "categoryId": 50996,
            "categoryName": "국내도서>소설/시/희곡>일본소설>1950년대 이전 일본소설",
            "publisher": "더클래식",
            "customerReviewRank": 0
        },
        {
            "title": "인간 실격",
            "link": "https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=369821373&amp;copyPaper=1&amp;ttbkey=ttbchaheesun5311101001&amp;start=api",
            "author": "다자이 오사무 지음, 더페이지 옮김",
            "pubDate": "2025-08-14",
            "description": "인간 실격은 단순한 패배자의 기록이 아니다. 그것은 삶의 진실에 너무 가까이 다가가 버린 한 인간의 초상화이며, 세상이 요구하는 ‘정상’의 모습에 끝내 자신을 맞추지 못한 이의 비극이다. 이 작품은 읽는 이로 하여금, 나의 내면 깊은 곳에도 숨어 있는 ‘요조’를 마주하게 만든다.",
            "creator": "aladin",
            "isbn": "K592030023",
            "isbn13": "9791171420889",
            "itemId": 369821373,
            "priceSales": 12420,
            "priceStandard": 13800,
            "stockStatus": "",
            "mileage": 690,
            "cover": "https://image.aladin.co.kr/product/36982/13/coversum/k592030023_1.jpg",
            "categoryId": 50996,
            "categoryName": "국내도서>소설/시/희곡>일본소설>1950년대 이전 일본소설",
            "publisher": "열린문학",
            "customerReviewRank": 0
        },
        {
            "title": "인간 실격",
            "link": "https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=368383411&amp;copyPaper=1&amp;ttbkey=ttbchaheesun5311101001&amp;start=api",
            "author": "다자이 오사무 지음, 김경일 기획",
            "pubDate": "2025-07-29",
            "description": "",
            "creator": "aladin",
            "isbn": "K502030208",
            "isbn13": "9791189217648",
            "itemId": 368383411,
            "priceSales": 11520,
            "priceStandard": 12800,
            "stockStatus": "",
            "mileage": 640,
            "cover": "https://image.aladin.co.kr/product/36838/34/coversum/k502030208_1.jpg",
            "categoryId": 50996,
            "categoryName": "국내도서>소설/시/희곡>일본소설>1950년대 이전 일본소설",
            "publisher": "저녁달",
            "customerReviewRank": 0
        },
        {
            "title": "인간 실격",
            "link": "https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=367592939&amp;copyPaper=1&amp;ttbkey=ttbchaheesun5311101001&amp;start=api",
            "author": "다자이 오사무 지음, 송태욱 옮김, 서영채 해설",
            "pubDate": "2025-07-09",
            "description": "&lt;그린비 도슨트 세계문학&gt; 여덟 번째 권으로 출간된 다자이 오사무의 『인간 실격』에서 도슨트 서영채는 모든 사람이 예외없이 한 번은 감당해야 할 생존의 실패를 이야기한다.",
            "creator": "aladin",
            "isbn": "K402030296",
            "isbn13": "9791194513261",
            "itemId": 367592939,
            "priceSales": 8100,
            "priceStandard": 9000,
            "stockStatus": "",
            "mileage": 270,
            "cover": "https://image.aladin.co.kr/product/36759/29/coversum/k402030296_1.jpg",
            "categoryId": 51440,
            "categoryName": "국내도서>인문학>철학 일반>교양 철학",
            "publisher": "그린비",
            "customerReviewRank": 0
        },
        {
            "title": "인간 실격",
            "link": "https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=366550432&amp;copyPaper=1&amp;ttbkey=ttbchaheesun5311101001&amp;start=api",
            "author": "다자이 오사무 지음, 홍은주 옮김",
            "pubDate": "2025-06-22",
            "description": "문학동네는 우울과 파멸의 작가라는 이미지가 강했던 다자이의 밝고 유쾌한 면모를 보여주는 소설집 『쓰가루·석별·옛날이야기』를 출간한 데 이어, 그의 마지막 완성작이자 명실상부한 대표작 『인간 실격』을 홍은주 번역가의 치밀하고 섬세한 번역으로 선보인다.",
            "creator": "aladin",
            "isbn": "K452030089",
            "isbn13": "9791141602383",
            "itemId": 366550432,
            "priceSales": 8100,
            "priceStandard": 9000,
            "stockStatus": "",
            "mileage": 450,
            "cover": "https://image.aladin.co.kr/product/36655/4/coversum/k452030089_1.jpg",
            "categoryId": 50996,
            "categoryName": "국내도서>소설/시/희곡>일본소설>1950년대 이전 일본소설",
            "publisher": "문학동네",
            "customerReviewRank": 0
        },
        {
            "title": "인간 실격",
            "link": "https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=362548706&amp;copyPaper=1&amp;ttbkey=ttbchaheesun5311101001&amp;start=api",
            "author": "다자이 오사무 지음, 오유리 옮김",
            "pubDate": "2025-04-27",
            "description": "다자이 오사무의 대표작 《인간 실격》은 나쓰메 소세키의 《마음》과 더불어 일본 근대문학의 양대 소설로 평가받으며 초판을 출간한 신초샤의 문고본만 누계 670만 부 이상 판매되었고, 현재까지 1,200만 부 이상 판매되었다.",
            "creator": "aladin",
            "isbn": "8931024835",
            "isbn13": "9788931024838",
            "itemId": 362548706,
            "priceSales": 7200,
            "priceStandard": 8000,
            "stockStatus": "",
            "mileage": 400,
            "cover": "https://image.aladin.co.kr/product/36254/87/coversum/8931024835_1.jpg",
            "categoryId": 50996,
            "categoryName": "국내도서>소설/시/희곡>일본소설>1950년대 이전 일본소설",
            "publisher": "문예출판사",
            "customerReviewRank": 0
        }
    ]
};
```

### 요청 제한

- 일일 쿼리 호출 수 가 5,000건으로 제한되며, 호출량 증대나 추가적인 DB 스펙이 필요할 경우 프리미엄 API를 신청할 수 있습니다.

## [알라딘 Open API - 상품 조회](https://github.com/boostcampwm2025/and03-boostcamp/discussions/54)

### 요청 형식

#### TTBKey(String)

- **필수 파라미터**
- API 사용을 위해 부여받은 TTBKey 값

#### ItemId(String/Integer)

- **필수 파라미터**
- 상품을 구분짓는 유일한 값
- ItemIdType으로 정수값과 ISBN 중에 택일

#### ItemIdType

- 조회용 파라미터

| 값                 | 설명      |
| ----------------- | ------- |
| ISBN(기본값) | ISBN 10자리 |
| ISBN13 | ISBN 13자리 |
| ItemId | 알라딘 고유의 ItemId |

#### Output

- 응답 출력 방식

| 값                 | 설명      |
| ----------------- | ------- |
| XML(기본값) | XML |
| JS  | JSON |

### 응답 결과

- 상품 조회 응답 결과값은 검색 응답 결과값에 부가정보가 추가된 것입니다.
- 상품 단일 조회에 대한 응답이므로 한 아이템에 대한 정보의 응답만 받을 수 있습니다.
- item-bookinfo의 하위 정보에 itemPage, 책의 전체 페이지 수 정보가 포함되어 있습니다.
- 응답 끝에 세미콜론이 붙어 있어 직렬화 전에 제거가 필요합니다.

```json
{
    "version": "20070901",
    "title": "알라딘 상품정보 - Do it! 깡샘의 안드로이드 앱 프로그래밍 with 코틀린",
    "link": "https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=356413031",
    "pubDate": "Wed, 07 Jan 2026 11:36:21 GMT",
    "imageUrl": "http://www.aladin.co.kr/ucl_editor/img_secur/header/2010/logo.jpg",
    "totalResults": 1,
    "startIndex": 1,
    "itemsPerPage": 1,
    "query": "isbn13=9791163036739",
    "searchCategoryId": 0,
    "searchCategoryName": "",
    "item": [
        {
            "title": "Do it! 깡샘의 안드로이드 앱 프로그래밍 with 코틀린 - 친절한 문법 설명 + 19개 실습 예제로 배우는 모바일 앱 개발, 개정 4판",
            "link": "https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=356413031&amp;copyPaper=1&amp;ttbkey=ttbjmh07152019001&amp;start=api",
            "author": "강성윤 지음",
            "pubDate": "2025-01-31",
            "description": "안드로이드 15(바닐라아이스크림)를 기준으로 달라진 안드로이드 개발 과정을 담아 개정했으며, 실습 소스 코드를 업데이트했을 뿐만 아니라 제트팩 컴포즈와 같이 ‘요즘’ 개발 트렌드를 반영한 내용을 추가해 책의 완성도를 한층 높였다.",
            "creator": "aladin",
            "isbn": "K122036609",
            "isbn13": "9791163036739",
            "itemId": 356413031,
            "priceSales": 37800,
            "priceStandard": 42000,
            "stockStatus": "",
            "mileage": 2100,
            "cover": "https://image.aladin.co.kr/product/35641/30/coversum/k122036609_1.jpg",
            "categoryId": 55979,
            "categoryName": "국내도서>컴퓨터/모바일>모바일 프로그래밍>안드로이드",
            "publisher": "이지스퍼블리싱",
            "customerReviewRank": 10,
            "bookinfo": {
                "subTitle": "친절한 문법 설명 + 19개 실습 예제로 배우는 모바일 앱 개발, 개정 4판",
                "originalTitle": "",
                "itemPage": 740,
                "toc": "<p><B>첫째마당 | 안드로이드 앱 개발 준비하기</B><BR>\n<BR>\n01장 개발 환경 준비하기<BR>\n__01-1 안드로이드 스튜디오 설치하기 <BR>\n__01-2 첫 번째 앱 만들기<BR>\n__01-3 앱 실행하기 <BR>\n__01-4 앱 출시하기<BR>\n<BR>\n02장 안드로이드 앱의 기본 구조 <BR>\n__02-1 안드로이드 소개 <BR>\n__02-2 안드로이드 앱 개발의 특징 <BR>\n__02-3 앱 구성 파일 분석 <BR>\n<BR>\n<B>둘째마당 | 코틀린 이해하기 </B><BR>\n<BR>\n03장 코틀린 시작하기 <BR>\n__03-1 코틀린 언어 소개 <BR>\n__03-2 변수와 함수 <BR>\n__03-3 조건문과 반복문 <BR>\n<BR>\n04장 코틀린 객체지향 프로그래밍 <BR>\n__04-1 클래스와 생성자<BR>\n__04-2 클래스를 재사용하는 상속<BR>\n__04-3 코틀린의 클래스 종류 <BR>\n<BR>\n05장 코틀린의 유용한 기법 <BR>\n__05-1 람다 함수와 고차 함수 <BR>\n__05-2 널 안전성<BR>\n<BR>\n<B>셋째마당 | 앱의 기본 기능 구현하기 </B><BR>\n<BR>\n06장 뷰를 이용한 화면 구성 <BR>\n__06-1 화면을 구성하는 방법 <BR>\n__06-2 뷰 클래스 <BR>\n__06-3 기본적인 뷰 살펴보기 <BR>\n__06-4 뷰 바인딩 <BR>\n__06-5 카카오톡 비밀번호 확인 화면 만들기 [Do it! 실습]  <BR>\n<BR>\n07장 뷰를 배치하는 레이아웃 <BR>\n__07-1 선형으로 배치 ― LinearLayout <BR>\n__07-2 상대 위치로 배치 ― RelativeLayout <BR>\n__07-3 겹쳐서 배치 ― FrameLayout <BR>\n__07-4 표 형태로 배치 ― GridLayout <BR>\n__07-5 계층 구조로 배치 ― ConstraintLayout <BR>\n__07-6 전화 앱의 키패드 화면 만들기 [Do it! 실습] <BR>\n<BR>\n08장 사용자 이벤트 처리하기 <BR>\n__08-1 터치와 키 이벤트 <BR>\n__08-2 뷰 이벤트 <BR>\n__08-3 시계 앱의 스톱워치 기능 만들기 [Do it! 실습] <BR>\n<BR>\n09장 리소스 활용하기 <BR>\n__09-1 리소스의 종류와 특징 <BR>\n__09-2 리소스 조건 설정 <BR>\n__09-3 폰 크기의 호환성 <BR>\n__09-4 메신저 앱의 인트로 화면 만들기 [Do it! 실습]  <BR>\n<BR>\n10장 다이얼로그와 알림 이용하기 <BR>\n__10-1 API 레벨 호환성 고려하기 <BR>\n__10-2 퍼미션 설정하기 <BR>\n__10-3 다양한 다이얼로그 <BR>\n__10-4 소리와 진동 알림 <BR>\n__10-5 알림 띄우기 <BR>\n__10-6 카카오톡 알림 만들기 [Do it! 실습]  <BR>\n<BR>\n<B>넷째마당 | 구글의 라이브러리로 화면 구성하기 </B><BR>\n<BR>\n11장 제트팩 라이브러리 <BR>\n__11-1 제트팩과 androidx 소개 <BR>\n__11-2 appcompat 라이브러리 ― API 호환성 해결 <BR>\n__11-3 프래그먼트 ― 액티비티처럼 동작하는 뷰 <BR>\n__11-4 리사이클러 뷰 ― 목록 화면 구성 <BR>\n__11-5 뷰 페이저2 ― 스와이프로 넘기는 화면 구성 <BR>\n__11-6 드로어 레이아웃 ― 옆에서 열리는 화면 구성 <BR>\n__11-7 제트팩을 이용해 화면 만들기 [Do it! 실습]  <BR>\n<BR>\n12장 머티리얼 라이브러리 <BR>\n__12-1 앱바 사용하기 <BR>\n__12-2 탭 레이아웃 ― 탭 버튼 구성 <BR>\n__12-3 내비게이션 뷰 ― 드로어 화면 구성 <BR>\n__12-4 확장된 플로팅 액션 버튼 <BR>\n__12-5 머티리얼 라이브러리로 화면 구성하기 [Do it! 실습]  <BR>\n<BR>\n<B>다섯째마당 | 컴포넌트 이해하기</B><BR>\n<BR>\n13장 액티비티 컴포넌트 <BR>\n__13-1 인텐트 이해하기 <BR>\n__13-2 액티비티 생명주기 <BR>\n__13-3 액티비티 ANR 문제와 코루틴 <BR>\n__13-4 할 일 목록 앱 만들기 [Do it! 실습] <BR>\n<BR>\n14장 브로드캐스트 리시버 컴포넌트 <BR>\n__14-1 브로드캐스트 리시버 이해하기 <BR>\n__14-2 시스템 상태 파악하기 <BR>\n__14-3 배터리 정보 앱 만들기 [Do it! 실습]  <BR>\n<BR>\n15장 서비스 컴포넌트 <BR>\n__15-1 서비스 이해하기 <BR>\n__15-2 바인딩 서비스 <BR>\n__15-3 백그라운드 제약 <BR>\n__15-4 잡 스케줄러 <BR>\n__15-5 MP3 재생 앱 만들기 [Do it! 실습]  <BR>\n<BR>\n16장 콘텐츠 프로바이더 컴포넌트 <BR>\n__16-1 콘텐츠 프로바이더 이해하기 <BR>\n__16-2 안드로이드 기본 앱과 연동하기 <BR>\n__16-3 카메라, 갤러리 앱과 연동하는 앱 만들기 [Do it! 실습]  <BR>\n<BR>\n<B>여섯째마당 | 앱에 다양한 기능 추가하기 </B><BR>\n<BR>\n17장 저장소에 데이터 보관하기 <BR>\n__17-1 데이터베이스에 보관하기 <BR>\n__17-2 파일에 보관하기 <BR>\n__17-3 공유된 프리퍼런스에 보관하기 <BR>\n__17-4 개선된 할 일 목록 앱 만들기 [Do it! 실습]  <BR>\n<BR>\n18장 네트워크 프로그래밍 <BR>\n__18-1 스마트폰 정보 구하기 <BR>\n__18-2 HTTP 통신하기 <BR>\n__18-3 이미지 처리하기 ― Glide 라이브러리 <BR>\n__18-4 뉴스 앱 만들기 [Do it! 실습]  <BR>\n<BR>\n19장 위치 정보 활용하기 <BR>\n__19-1 사용자 위치 얻기 <BR>\n__19-2 구글 지도 활용하기 <BR>\n__19-3 구글 지도 앱 만들기 [Do it! 실습]  <BR>\n<BR>\n<B>일곱째마당 | 파이어베이스와 연동하기</B> <BR>\n<BR>\n20장 파이어베이스 연동과 인증 기능 <BR>\n__20-1 파이어베이스 이해하기 <BR>\n__20-2 파이어베이스 연동하기 <BR>\n__20-3 인증 기능 이용하기 <BR>\n__20-4 회원가입과 로그인 기능 만들기 [Do it! 실습]  <BR>\n<BR>\n21장 파이어스토어, 스토리지, FCM <BR>\n__21-1 파이어스토어 데이터베이스 <BR>\n__21-2 파이어베이스 스토리지 <BR>\n__21-3 이미지 공유 앱 만들기 [Do it! 실습]  <BR>\n__21-4 파이어베이스 클라우드 메시징 <BR>\n__21-5 서버에서 보내는 알림 받기 [Do it! 실습]  <BR>\n<BR>\n<B>여덟째마당 | 컴포즈 활용하기 </B><BR>\n<BR>\n22장 제트팩 컴포즈<BR>\n__22-1 컴포즈 이해하기<BR>\n__22-2 상태 다루기<BR>\n__22-3 컴포즈로 화면 구성하기<BR>\n__22-4 컴포즈로 뉴스 앱 만들기 [Do it! 실습]<BR>\n<BR>\n찾아보기</p>",
                "letslookimg": [
                    "https://image.aladin.co.kr/product/space.gif",
                    "https://image.aladin.co.kr/product/space.gif",
                    "https://image.aladin.co.kr/product/space.gif"
                ],
                "authors": [
                    {
                        "authorType": "author",
                        "authorid": 5805582,
                        "desc": "지은이",
                        "name": "강성윤"
                    }
                ],
                "ebookList": [
                    {
                        "itemId": 358899347,
                        "isbn": "E452635575",
                        "priceSales": 29000,
                        "link": "https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=358899347"
                    }
                ]
            }
        }
    ]
};
```

### 요청 제한

- 일일 쿼리 호출 수 가 5,000건으로 제한되며, 호출량 증대나 추가적인 DB 스펙이 필요할 경우 프리미엄 API를 신청할 수 있습니다.

## 최종 결과

- 검색 결과의 정확도와 선명한 책 표지 이미지를 제공하는 네이버 API를 검색 시 연동하기로 했습니다.
- 페이지 정보가 필요하므로 알라딘 API를 저장 시 연동하기로 했습니다.
    - 선택한 검색 결과의 ISBN을 토대로 API의 Query에 입력하여 가져올 수 있습니다.