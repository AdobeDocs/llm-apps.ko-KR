---
title: 처음부터 작업 만들기
description: Adobe LLM 앱에서 작업을 정의한 다음 AI 코딩 도우미를 사용하여 또는 손으로 핸들러와 EDS 위젯을 빌드하고 테스트한 다음 배포합니다.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '2453'
ht-degree: 0%
---

# 처음부터 작업 만들기 {#create-action-from-scratch}

>[!IMPORTANT]
>
>LLM 앱은 모든 AEM Sites Cloud Service 고객이 자체 앱을 개발하고 관리할 수 있습니다. 계량이 시작되면 각 앱 호출은 고객의 AEM Sites 콘텐츠 요청에 계산됩니다. Adobe은 계량 시행 전 계량 요율과 시작 날짜를 발표합니다.

>[!NOTE]
>
>이 안내서에서는 Adobe EDS(Edge Delivery Services)에 대해 기본적으로 잘 알고 있다고 가정합니다. EDS를 처음 사용하는 경우 위젯에 연결하기 전에 먼저 [EDS 개발자 자습서](https://www.aem.live/developer/tutorial) 및 [블록 살펴보기](https://www.aem.live/docs/exploring-blocks)를 읽고 필수 사항(블록, `decorate` 함수 및 EDS 프로젝트 구조)을 알아보십시오.

플랫폼에서 생성하지 않은 기능을 추가합니다. [!DNL LLM Apps]에서 작업을 정의한 다음 해당 처리기를 빌드하고, 작업이 시각적 결과를 표시하는 경우 해당 위젯을 빌드합니다.

**이 안내서:** AI 코딩 도우미를 사용하여 처리기와 위젯을 자동으로 쓰고 확인하는 새 작업을 만드는 방법을 알아봅니다. 이후 섹션에서는 검토 또는 직접 작업을 구축하기 위해 각 부분을 자세히 설명합니다.

첫 번째 앱의 경우 [앱을 만들기](/help/guides/create-app.md)로 시작한 다음 [작업을 만들기](/help/guides/creating-actions.md)합니다. 작업 만들기 안내서에서는 웹 사이트에서 자동 생성 및 수동 만들기에 대해 설명합니다.

## 시작하기에 앞서

다음이 필요합니다.

- LLM 앱.
- 앱의 핸들러 및 EDS 저장소에 액세스합니다. 플레이그라운드 앱의 경우 [자신을 공동 작업자로 초대](/help/guides/create-app.md#playground-repository-access)합니다.
- 리포지토리가 있는 앱의 경우 [앱을 변경할 수 있는 권한](/help/guides/permissions.md#own-repositories)을(를) 사용합니다. 앱에 **[!UICONTROL 읽기 전용]**&#x200B;이 표시되면 [읽기 전용 앱](/help/guides/permissions.md#read-only)을 참조하세요.

## 액션이 일치하는 방식

작업에는 각각 다른 위치에 최대 4개의 부품이 있습니다.

| 부분 | Where it live | 설명 |
|---|---|---|
| 작업 메타데이터 | [!DNL LLM Apps] UI | 이름, 코드 식별자, 설명, 입력 매개 변수 및 위젯 설정. LLM 플랫폼은 설명을 사용하여 작업을 호출할 시기를 결정합니다. |
| 핸들러 | 처리기 리포지토리, `actions/<code-identifier>/index.js` | LLM 플랫폼에서 작업을 호출할 때 실행됩니다. `content`의 텍스트와 `structuredContent`의 위젯에 대한 데이터를 반환합니다. |
| 위젯 블록 | EDS 저장소, `blocks/<code-identifier>/` | LLM 플랫폼 내에서 처리기의 `structuredContent`을(를) 렌더링합니다. |
| 위젯 페이지 | EDS 콘텐츠, 게시됨 | 블록이 포함된 페이지입니다. 해당 URL은 작업의 **[!UICONTROL 위젯 URL]**&#x200B;입니다. |

사용자의 프롬프트가 작업과 일치하면 LLM 플랫폼이 핸들러를 호출합니다. 그런 다음 위젯 페이지를 로드하고 핸들러 결과를 블록에 전달합니다. 텍스트 전용 작업에는 메타데이터와 핸들러만 필요합니다.

## AI 코딩 도우미를 사용하여 작업 빌드 {#build-with-ai}

각 처리기 리포지토리에는 `.claude/skills/`의 에이전트 스킬 `llm-apps-action-author`이(가) 포함되어 있습니다. 에이전트 스킬은 AI 코딩 도우미가 매칭 작업을 위해 로드하는 명령어 및 스크립트 세트이다. 작업의 코드 식별자 및 입력 매개 변수가 주어지면 이 기술은 도우미에게 다음 작업을 안내합니다.

- 핸들러, 해당 테스트 및 예제 입력을 기록합니다.
- 핸들러가 반환하는 데이터를 정확히 읽을 수 있도록 EDS 위젯 블록을 씁니다.
- 처리기와 블록 간에 테스트, 린트 및 계약 확인을 실행합니다.
- URL이 채워진 [!DNL LLM Apps]의 나머지 단계 및 EDS 콘텐츠를 알려줍니다.

도우미를 사용하여 작업을 작성하려면 다음을 수행합니다.

1. [작업 메타데이터 만들기](#create-the-action-metadata)에 설명된 대로 [!DNL LLM Apps]에서 작업을 만듭니다. **[!UICONTROL 코드 식별자]** 및 입력 매개 변수를 참고하십시오. 작업을 설명하는 방법을 잘 모를 경우 저장하기 전에 도우미에게 설명에 대한 도움을 요청하십시오.
1. 핸들러 저장소 및 EDS 저장소를 동일한 상위 폴더로 복제합니다.

   ```text
   my-app/        ← handler repository
   my-app-eds/    ← EDS repository
   ```

   이 기술은 `-eds` 접미사가 있는 핸들러 리포지토리와 같은 EDS 리포지토리를 찾습니다. 그렇지 않으면 프롬프트에 EDS 저장소 경로를 포함합니다.

1. AI 코딩 도우미에서 핸들러 저장소를 엽니다. 도우미가 `.claude/skills/`에서 기술을 자동으로 로드하지 않는 경우 &quot;`.claude/skills/llm-apps-action-author/SKILL.md`을(를) 읽고 팔로우하십시오&quot;라는 메시지를 표시하세요.
1. 코드 식별자, 입력 매개 변수, 작업에 위젯이 있는지 여부 및 수행할 작업을 지정하는 프롬프트를 입력합니다. 아래 예를 참조하십시오.
1. 변경 사항 및 요약을 검토합니다. 그런 다음 도우미 목록의 단계를 완료합니다. 두 저장소 모두 푸시, [위젯 페이지 게시](#publish-the-widget-page), 위젯 URL 설정, [배포 및 테스트](#deploy-and-test).

### 프롬프트 예

API를 호출하는 위젯을 사용한 작업:

```text
I created the action search-products in LLM Apps. Its parameters are category
(string, optional) and query (string, optional). Implement the handler: call the
product API whose origin is in the PRODUCT_API_ORIGIN app variable and return the
matching products. Create its EDS widget block in ../my-app-eds that shows the
products as cards.
```

자리 표시자 작업, 전체 흐름을 먼저 시도하려면:

```text
I created the action savings-calculator with no parameters. Write a placeholder
handler and a static EDS widget block for it.
```

텍스트 전용 작업:

```text
Implement the text-only action order-status. It takes order_id (string, required)
and returns the order status as text. It has no widget.
```

아직 존재하지 않는 작업:

```text
I want an action that compares two products side by side. Walk me through creating
it in LLM Apps, help me write its description, then implement it.
```

기존 작업으로 변경:

```text
I added the parameter max_results (integer, optional) to search-products in
LLM Apps. Update the handler, tests, and widget block.
```

>[!IMPORTANT]
>
>생성된 코드를 병합하기 전에 기여도를 검토하는 것과 같이 검토하십시오. 어시스턴트는 작동하고 테스트된 시작점을 만듭니다. API 및 최종 위젯 디자인에 대한 오류 처리와 같은 프로덕션 동작은 사용자가 담당합니다.

이 안내서의 나머지 부분에서는 각 단계에 대해 자세히 설명합니다. 이를 사용하여 도우미의 작업을 검토하거나 손으로 작업을 작성합니다.

## 작업 계획

하나의 명확한 사용자 작업을 중심으로 각 작업을 디자인합니다. UI를 열기 전에 다음을 정의합니다.

- **의도** — 사용자가 수행하려는 작업입니다.
- **설명** — 작업을 선택할 때입니다.
- **입력** — 사용자에게 필요한 최소 정보입니다.
- **결과** — 처리기에서 반환된 텍스트 및 구조적 데이터입니다.
- **동작** — 작업에서 데이터를 읽는지, 데이터를 변경하는지, 외부 시스템을 호출하는지 여부를 지정합니다.
- **위젯** — 결과에 시각적 인터페이스가 필요한지 여부.

예를 들어 **제품 검색** 작업에 이 계획을 사용합니다.

```text
Intent: Find products matching a category or search phrase
Inputs:
  category: optional string
  query: optional string
Result:
  content: text summary
  structuredContent: products and total count
Behavior: read-only, idempotent, open-world
Widget: product cards
```

관련된 작업이지만 다른 작업은 별도로 유지합니다. 작업에 입력, 위험 및 확인 요구 사항이 다르므로 제품 검색 및 제품 구매에 대해 별도의 작업을 사용하십시오.

## 작업 메타데이터 만들기 {#create-the-action-metadata}

앱을 열고 **[!UICONTROL 작업]**&#x200B;을 선택한 다음 **[!UICONTROL 작업 만들기]**&#x200B;를 선택합니다.

**[!UICONTROL 새 작업 만들기]** 대화 상자에는 4개의 탭이 있습니다. **[!UICONTROL 작업 세부 정보]**, **[!UICONTROL LLM 위젯 세부 정보]**, **[!UICONTROL 응용 프로그램 인사이트]** 및 **[!UICONTROL ChatGPT 확장]**. 대화 상자가 **[!UICONTROL 작업 세부 정보]**&#x200B;에서 열립니다. 저장된 작업 편집기는 동일한 탭을 사용합니다.

선택적 **[!UICONTROL ChatGPT 확장]** 설정을 사용하면 사용자가 앱을 직접 열거나, 사용자 지정 파일 뷰어를 사용하거나, 지원되는 클라이언트의 작성기에서 리소스를 찾을 수 있습니다. 해당 작업 및 위젯 동작이 준비되면 이를 구성합니다. [ChatGPT 확장 구성](/help/guides/chatgpt-extensions.md)을 참조하세요.

### 작업 정보 및 입력 매개 변수 입력

![새 작업 만들기 — 작업 이름, 코드 식별자, 설명 및 두 개의 입력 매개 변수가 있는 작업에 대한 세부 정보](/help/assets/guide-create-action/action-basic-info.png)

**[!UICONTROL 작업 정보]**&#x200B;에서 다음을 입력하십시오.

- **[!UICONTROL 작업 이름]** — *제품 검색*&#x200B;과 같은 짧은 작업 이름.
- **[!UICONTROL 설명]** - 작업을 사용할 시점과 반환된 내용을 설명합니다.

대화 상자는 `search-products`과(와) 같은 이름에서 **[!UICONTROL 코드 식별자]**&#x200B;을(를) 파생합니다. 식별자는 만든 후에 수정되며, 앱 내에서 고유해야 합니다. 핸들러 폴더에 정확한 식별자를 사용하십시오.

유용한 설명은 다음과 같습니다.

```text
Search the product catalog by category or keyword. Returns matching
products with their names, prices, categories, and image URLs.
```

*제품 정보를 가져옵니다*&#x200B;와 같이 모호한 설명을 사용하지 마십시오. LLM 플랫폼은 설명을 사용하여 작업 중에서 선택합니다.

**[!UICONTROL 입력 매개 변수]**&#x200B;에서 처리기가 허용하는 각 값에 대해 **[!UICONTROL 매개 변수 추가]**&#x200B;를 한 번 선택합니다. 각 매개 변수에 대해 다음을 입력합니다.

- **[!UICONTROL 매개 변수 이름]** — 핸들러가 받는 키입니다.
- **[!UICONTROL 유형]** — 문자열, 숫자, 정수, 부울, 개체 또는 파일.
- **[!UICONTROL 필수]** — 작업에 값이 필요한지 여부입니다.
- **[!UICONTROL 설명]** — 값을 추출하는 방법입니다.

**제품 검색**&#x200B;의 경우:

```text
category
  Type: String
  Required: No
  Description: Product category used to narrow the catalog.

query
  Type: String
  Required: No
  Description: Product name or search phrase.
```

안정적인 매개 변수 이름을 사용하십시오. 이름을 변경하려면 핸들러 및 해당 테스트도 변경해야 합니다.

### LLM 설정 구성

**[!UICONTROL LLM 설정]**&#x200B;을 확장합니다. 섹션은 기본적으로 축소됩니다.

![새 작업 만들기 — 주석, OpenAI 메타데이터 상태 텍스트 및 가시성을 포함한 LLM 설정](/help/assets/guide-create-action/action-llm-settings.png)

**[!UICONTROL 주석]**&#x200B;에서 작업에 대해 true인 힌트만 선택합니다.

- **[!UICONTROL 파괴적 힌트]** - 작업을 통해 데이터를 삭제하거나 영구적으로 변경할 수 있습니다.
- **[!UICONTROL Idempotent(동일한 인수 = 추가 효과 없음)]** — 동일한 요청을 반복하면 동일한 효과가 있습니다.
- **[!UICONTROL Open world 힌트]** - 작업이 외부 시스템과 통신합니다.
- **[!UICONTROL 읽기 전용 힌트]** — 작업이 데이터를 변경하지 않습니다.

예를 들어 제품 검색은 일반적으로 읽기 전용, idempotent 및 open-world입니다.

**[!UICONTROL OpenAI 메타데이터]**&#x200B;에서 작업이 실행되는 동안 표시되는 짧은 메시지와 작업이 완료된 후 표시할 짧은 메시지를 각각 최대 64자까지 입력하십시오.

```text
Invoking status text: Searching products...
Invoked status text: Products found
```

**[!UICONTROL 가시성]**&#x200B;에서:

- **[!UICONTROL AI 모델에 표시]**&#x200B;하여 모델이 작업을 선택할 수 있습니다.
- **[!UICONTROL 앱 표면에 위젯으로 표시]**&#x200B;에 구성된 위젯이 표시됩니다.

가시성은 위젯 유형을 선택하지 않습니다. 텍스트 전용 작업의 경우 **[!UICONTROL LLM 위젯 세부 정보]** > **[!UICONTROL 위젯 유형]**&#x200B;에서 **[!UICONTROL 대화형 UI 없음]**&#x200B;을 선택합니다.

### Application Insights 구성 {#configure-analytics}

**[!UICONTROL 응용 프로그램 인사이트]**&#x200B;를 엽니다. **[!UICONTROL 사용자 의도 수집]**&#x200B;이(가) 기본적으로 선택됩니다. LLM 플랫폼은 작업이 실행될 때 사용자가 수행하려고 했던 작업에 대한 간단한 익명화된 요약을 만듭니다.

자신의 [!DNL Adobe Analytics] 또는 [!DNL Customer Journey Analytics]을(를) 설정하면 사용자 의도도 거기에 전송됩니다. [Adobe Analytics 및 Customer Journey Analytics 설정](/help/guides/analytics-setup.md)을 참조하세요.

요약을 안내하는 확인란 아래의 지침을 검토하십시오. 이를 민감하지 않고 익명으로 처리되도록 제한하고 개인정보 처리방침에 데이터 수집을 설명합니다. 이 지침에는 최대 2,000자까지 사용할 수 있습니다. 요약을 수집하지 않으려면 **[!UICONTROL 사용자 의도 수집]**&#x200B;을 지웁니다.

![새 작업 만들기 — 사용자 의도와 기본 지침을 수집하여 응용 프로그램 인사이트 구성](/help/assets/guide-create-action/action-analytics-user-intent.png)

전체 필드 정의는 [작업 및 위젯 필드](/help/reference/reference-docs.md)를 참조하세요.

## 위젯 구성

**[!UICONTROL LLM 위젯 세부 정보]**&#x200B;를 엽니다. 텍스트 전용 작업의 경우 **[!UICONTROL 위젯 유형]**&#x200B;에서 **[!UICONTROL 대화형 UI 없음]**&#x200B;을 선택하고 나머지 위젯 설정을 건너뜁니다.

![새 작업 만들기 — Edge Delivery Services 블록 및 예제 템플릿 URL이 선택된 LLM 위젯 세부 정보](/help/assets/guide-create-action/widget-metadata.png)

**[!UICONTROL 위젯 정보]**&#x200B;에서 다음을 구성하십시오.

- **[!UICONTROL 위젯 유형]** — 대화형 위젯에 대해 **[!UICONTROL Edge Delivery Services 블록]**&#x200B;을 선택합니다.
- **[!UICONTROL 위젯 도메인]** — 위젯의 샌드박스 원본. UI는 앱 제출에 필요하고 앱별로 고유함을 식별합니다. EDS 페이지 URL과 동일하지 않습니다.
- **[!UICONTROL 위젯 설명]** — 위젯이 렌더링된 후 모델에서 말하는 것으로, 최대 512자입니다.

위젯 설명은 작업 설명과 다릅니다.

- **작업 설명**&#x200B;은(는) 모델이 작업을 호출할 시기를 결정하는 데 도움이 됩니다.
- **위젯 설명**&#x200B;은(는) `_meta["openai/widgetDescription"]`에 매핑되고 렌더링된 구성 요소에 표시되는 내용을 요약하므로 반복되는 설명이 줄어듭니다.

[!DNL LLM Apps]은(는) 위젯 설명을 구성 요소 메타데이터로 적용합니다. 핸들러에서 설명을 반환하지 마십시오.

**[!UICONTROL 템플릿 URL]**&#x200B;을(를) 확장하고 다음을 입력하십시오.

- **[!UICONTROL 스크립트 URL]** — EDS 위젯 진입점입니다.
- **[!UICONTROL 위젯 URL]** — 이 작업에 대해 게시된 EDS 페이지입니다.

일반적인 URL은 다음과 같습니다.

```text
Script URL:
https://main--<repo>--<owner>.aem.live/scripts/aem-embed.js

Widget URL:
https://main--<repo>--<owner>.aem.live/<widget-page>
```

**[!UICONTROL CSP 구성]**&#x200B;에서 자산 및 네트워크 요청에 필요한 위젯의 원본만 추가합니다. CSP가 완료되지 않은 경우 외부 리소스를 로드하는 위젯이 렌더링되지 않을 수 있습니다.

![새 작업 만들기 — 리소스, 연결, 프레임, 리디렉션 및 기본 URI 도메인 목록이 있는 CSP 구성](/help/assets/guide-create-action/widget-csp.png)

위젯 페이지가 아직 존재하지 않는 경우 템플릿 URL을 지금은 비워 둡니다. [위젯 페이지를 게시](#publish-the-widget-page)한 후 완료하십시오.

## 작업 저장

**[!UICONTROL 새 작업 만들기]**&#x200B;를 선택합니다. 작업이 작업 페이지에 **배포되지 않음** 배지와 함께 표시됩니다.

저장하면 메타데이터가 만들어지지만 작업에는 여전히 처리기가 필요합니다.

저장된 작업을 다시 열면 편집기에 동일한 탭이 표시됩니다. 나중에 편집 내용을 저장하려면 **[!UICONTROL 변경 내용 저장]**&#x200B;을 선택합니다.

## 핸들러 구현

연결된 핸들러 저장소를 복제하고 해당 종속성을 설치합니다.

```bash
npm install
```

만들기:

```text
actions/
└── search-products/
    └── index.js
```

폴더 이름은 작업 편집기에 표시된 작업의 코드 식별자와 일치해야 합니다.

전체 결과 계약 및 처리기-위젯 관계에 대해서는 [생성된 처리기 사용자 지정](/help/guides/customize-handler.md)을 참조하십시오.

### 핸들러 계약

비동기 함수 하나를 내보냅니다.

```javascript
module.exports = async (args) => {
  return {
    content: [
      { type: 'text', text: 'Response for the LLM platform.' }
    ],
    structuredContent: {
      // Data for the widget.
    }
  };
};
```

핸들러가 UI에 정의된 매개 변수를 수신합니다.

### `content` 반환

LLM 플랫폼은 `content`을(를) 텍스트 대체 항목으로 읽습니다.

```javascript
content: [
  { type: 'text', text: 'Found 3 matching products.' }
]
```

작업에 위젯이 있는 경우에도 항상 유용한 `content`을(를) 반환합니다.

### `structuredContent` 반환

위젯은 `structuredContent`을(를) 일반 개체로 사용합니다.

```javascript
structuredContent: {
  products: [
    { id: 'P-100', name: 'Product A', price: '$20' }
  ],
  total: 1
}
```

셰이프는 EDS 블록이 `bridge.toolResult`에서 읽는 것과 일치해야 합니다.

### API 연결

서버측 처리기에서 API 호출을 유지합니다. 이 예에서는 공개 제품 API를 호출합니다. 이름이 `PRODUCT_API_ORIGIN`인 [앱 변수](/help/guides/app-variables.md)에서 API의 HTTPS 원본을 구성하십시오. 이 예제에서는 위에 정의된 `query` 및 `category` 매개 변수를 수락하고 하나 이상의 매개 변수를 필요로 하며 자격 증명이 필요하지 않습니다.

```javascript
const { getVariable } = require('@adobe/llm-apps-runtime');

module.exports = async ({ query = '', category = '' } = {}, extra) => {
  const normalizedQuery = typeof query === 'string' ? query.trim() : '';
  const normalizedCategory = typeof category === 'string' ? category.trim() : '';
  if (typeof query !== 'string' || typeof category !== 'string'
      || (!normalizedQuery && !normalizedCategory)
      || normalizedQuery.length > 200 || normalizedCategory.length > 100) {
    return {
      isError: true,
      content: [{ type: 'text', text: 'Enter a valid product search.' }],
      structuredContent: { products: [], total: 0 }
    };
  }

  const apiOrigin = getVariable(extra, 'PRODUCT_API_ORIGIN');
  if (!apiOrigin) {
    throw new Error('Product API configuration is unavailable.');
  }

  const origin = new URL(apiOrigin);
  if (origin.protocol !== 'https:') {
    throw new Error('Product API configuration must use HTTPS.');
  }

  const url = new URL('/v1/products', origin);
  if (normalizedQuery) {
    url.searchParams.set('query', normalizedQuery);
  }
  if (normalizedCategory) {
    url.searchParams.set('category', normalizedCategory);
  }

  const response = await fetch(url, {
    signal: AbortSignal.timeout(8000)
  });

  if (!response.ok) {
    throw new Error('Product service request failed.');
  }

  const payload = await response.json();
  if (!payload || !Array.isArray(payload.products)
      || !payload.products.every((product) =>
        product
        && typeof product.id === 'string'
        && typeof product.name === 'string'
        && typeof product.price === 'string')) {
    throw new Error('Product service returned an unexpected response.');
  }

  const products = payload.products.map((product) => ({
    id: product.id,
    name: product.name,
    price: product.price
  }));

  return {
    content: [
      { type: 'text', text: `Found ${products.length} matching products.` }
    ],
    structuredContent: {
      products,
      total: products.length
    }
  };
};
```

소스 코드, 작업 메타데이터, 위젯 JavaScript, 로그 또는 사용자 대면 오류에 API 자격 증명을 넣지 마십시오. **[!UICONTROL 변수 및 암호]** UI는 현재 비밀이 아닌 민감하지 않은 변수만 지원합니다. API 토큰을 변수에 저장하지 마십시오. 업스트림 API에 자격 증명이 필요한 경우 연결하기 전에 승인된 서버측 자격 증명 메커니즘을 정렬하십시오.

프로덕션 코드의 경우 승인된 필드를 `structuredContent`에 매핑하기 전에 전체 업스트림 응답을 확인하십시오.

## 핸들러 테스트 추가

일치하는 테스트를 만듭니다.

```text
test/
└── actions/
    └── search-products.test.js
```

최소 테스트:

- 올바른 입력입니다.
- 입력이 누락되었거나 잘못되었습니다.
- 결과가 비어 있습니다.
- API 시간 초과 또는 실패.
- 잘못된 API 데이터입니다.
- 위젯에 필요한 `structuredContent` 셰이프입니다.

실행:

```bash
npm test
```

프로젝트 레이아웃 및 로컬 MCP 테스트는 [로컬 처리기 개발 및 테스트](/help/reference/development.md)를 참조하십시오.

## 로컬에서 작업 테스트

실행:

```bash
npm run dev:local
```

로컬 `actions.json`이(가) 없으면 서버에서 최소한의 메타데이터만 있고 입력 스키마 유효성 검사가 없는 처리기를 검색합니다.

MCP 검사기 또는 `curl`을(를) 사용하여 다음을 수행합니다.

1. 등록된 작업을 나열합니다.
2. 대표적인 인수로 새 작업을 호출합니다.
3. `content` 및 `structuredContent`을(를) 확인합니다.
4. 잘못되고 빈 요청을 테스트합니다.

## 위젯 블록 빌드 {#build-the-widget-block}

텍스트 전용 작업인 경우 이 섹션을 건너뜁니다.

위젯은 EDS 저장소의 Edge Delivery Services 블록입니다. 작업의 코드 식별자 뒤에 블록 폴더 이름을 지정합니다.

```text
blocks/
└── search-products/
    ├── search-products.js
    └── search-products.css
```

위젯 페이지에는 이 이름으로 블록이 로드되므로 이름이 정확하게 일치해야 합니다.

블록은 표준 EDS `decorate` 함수를 내보냅니다. LLM 플랫폼에서 위젯 스크립트 `aem-embed.js`이(가) 브리지를 두 번째 인수로 전달하고 블록에서 `bridge.toolResult`의 처리기 결과를 읽습니다.

```javascript
// Sample data with the same shape as the handler's structuredContent.
const PREVIEW_RESULT = {
  products: [{ id: 'P-100', name: 'Product A', price: '$20' }],
  total: 1
};

function render(block, data, isError) {
  const products = Array.isArray(data?.products) ? data.products : [];
  if (isError || products.length === 0) {
    const message = document.createElement('p');
    message.textContent = isError ? 'Product search is unavailable.' : 'No matching products were found.';
    block.replaceChildren(message);
    return;
  }
  const list = document.createElement('ul');
  products.forEach((product) => {
    const item = document.createElement('li');
    item.textContent = `${product.name} – ${product.price}`;
    list.append(item);
  });
  block.replaceChildren(list);
}

export default async function decorate(block, bridge) {
  const live = bridge?.isConnected && bridge.hostContext?.preview !== true;
  if (!live) {
    render(block, PREVIEW_RESULT, false);
    return;
  }
  const result = await bridge.toolResult;
  render(block, result?.structuredContent, result?.isError);
  bridge.autoResize(block);
}
```

다음 규칙을 따르십시오.

- 처리기가 `structuredContent`에서 반환하는 것과 동일한 속성 이름을 읽습니다. 처리기에서 `products` 및 `total`을(를) 반환합니다.
- `PREVIEW_RESULT`을(를) 처리기의 실제 결과와 같은 모양으로 유지합니다. LLM 플랫폼이 연결되지 않은 경우 미리보기가 표시됩니다.
- 브리지를 사용하기 전에 `bridge?.isConnected`을(를) 확인하십시오. 직접 EDS 페이지 보기에는 연결된 브리지가 없으며, `toolResult`은(는) 브리지가 없으면 확인되지 않습니다.
- 빈 위젯이 아닌 빈 및 오류 상태를 표시합니다.
- `textContent`과(와) 같은 안전한 DOM API를 사용하여 외부 값을 렌더링합니다. 외부 데이터를 HTML에 연결하지 마십시오.
- 블록의 CSS 범위를 블록 클래스로 지정합니다(예: `.search-products`).

샘플 데이터로 블록을 미리 보려면 EDS 저장소에서 로컬 EDS 서버를 시작합니다.

```bash
npx -y @adobe/aem-cli up
```

`http://localhost:3000/tools/widget-preview.html?block=search-products`을(를) 엽니다. 생성된 EDS 프로젝트에는 이 미리보기 페이지가 포함되어 있으며 콘텐츠 페이지는 필요하지 않습니다.

호스트 스타일, 후속 메시지 및 다른 작업 호출과 같은 전체 브리지 API에 대해서는 [생성된 위젯 사용자 지정](/help/guides/widgets.md)을 참조하십시오.

## 위젯 페이지 게시 {#publish-the-widget-page}

텍스트 전용 작업인 경우 이 섹션을 건너뜁니다.

1. 블록을 커밋하고 EDS 저장소로 푸시합니다. `main` 분기로 병합하면 블록 코드가 게시됩니다.
1. EDS 콘텐츠 소스에서 위젯에 대한 페이지를 만듭니다. 생성된 작업은 `/eds-widgets/<code-identifier>-demo` 경로를 사용합니다(예: `/eds-widgets/search-products-demo`).
1. 페이지에 표 하나를 추가합니다. 단일 헤더 셀은 코드 식별자인 블록 이름입니다.

   | 검색 제품 |
   |---|
   |   |

1. 페이지를 미리 보고 게시합니다.
1. 페이지 URL에 `.plain.html`을(를) 추가하면 페이지가 반환되고 `search-products` 블록이 포함되어 있는지 확인하십시오.

그런 다음 [!DNL LLM Apps]에서 작업을 열고 **[!UICONTROL LLM 위젯 세부 정보]**&#x200B;를 선택합니다. **[!UICONTROL 템플릿 URL]**&#x200B;에 다음을 입력하십시오.

```text
Script URL:
https://main--<repo>--<owner>.aem.page/scripts/aem-embed.js

Widget URL:
https://main--<repo>--<owner>.aem.page/eds-widgets/search-products-demo
```

EDS 사이트가 페이지를 제공하는 원본을 사용하십시오. EDS 사이트 이름은 GitHub 저장소 및 소유자 이름과 다를 수 있습니다. 해당 원본을 **[!UICONTROL CSP 구성]** 연결 및 리소스 도메인과 위젯이 로드되는 다른 원본에 추가합니다. **[!UICONTROL 변경 내용 저장]**&#x200B;을 선택합니다.

저장된 위젯 설정은 다음 배포 시 적용됩니다.

## 배포 및 테스트 {#deploy-and-test}

1. 핸들러 변경 사항을 커밋하고 푸시합니다. 위젯 작업의 경우 블록이 병합되고 위젯 페이지가 게시되는지 확인합니다.
2. 스테이징에 [앱을 배포](/help/guides/deploy-your-app.md)합니다.
3. [ChatGPT](/help/guides/test-in-chatgpt.md) 또는 [Cloud](/help/guides/test-in-claude.md)에서 앱을 테스트합니다.
4. 작업과 일치하는 프롬프트 및 해당 작업을 호출하지 않는 관련되지 않은 프롬프트로 작업 선택을 확인합니다.
5. 스테이지가 성공하면 프로덕션에 배포합니다.

일치하는 처리기 없이 메타데이터가 있는 경우 배포는 기본 스텁에 작업을 등록합니다. 사용자가 작업을 사용할 수 있게 만들기 전에 핸들러를 추가하십시오.
