---
title: 앱 만들기
description: 웹 사이트 또는 Cloud Manager에 추가된 자체 저장소를 사용하여 플레이그라운드에서 Adobe LLM 앱을 만듭니다.
source-git-commit: 62aaf04d1baea91a6df4cf052a05831007a739e0
workflow-type: tm+mt
source-wordcount: '2546'
ht-degree: 1%
---

# 앱 만들기 {#create-first-app}

>[!IMPORTANT]
>
>LLM 앱은 모든 AEM Sites Cloud Service 고객이 자체 앱을 개발하고 관리할 수 있습니다. 계량이 시작되면 각 앱 호출은 고객의 AEM Sites 콘텐츠 요청에 계산됩니다. Adobe은 계량 시행 전 계량 요율과 시작 날짜를 발표합니다.

LLM 앱에는 작업 처리기와 위젯에 각각 하나씩 두 개의 저장소와 이러한 저장소를 실행하는 서비스가 필요합니다. [개요](/help/overview/overview.md#key-concepts)에 설명된 대로 **작업 처리기**&#x200B;가 제품 찾기와 같은 작업을 수행하는 반면 **위젯**&#x200B;은(는) 그 결과를 대화의 대화형 경험으로 표시합니다. [!DNL Adobe I/O Runtime]은(는) 배포된 처리기를 실행하고 [!DNL Edge Delivery Services]은(는) 위젯을 제공합니다.

**이 안내서:** 플레이그라운드와 고유한 저장소 중에서 선택하는 방법과 각 옵션을 사용하여 앱을 만드는 방법에 대해 알아봅니다. 그런 다음 플레이그라운드 앱을 테스트하거나, 자체 저장소가 있는 앱에 대해 [작업 만들기](/help/guides/creating-actions.md)를 계속하십시오.

## 앱 생성 방법 선택 {#choose-option}

[Adobe LLM 앱](https://experience.adobe.com/llm-apps)을 엽니다. 시작 페이지는 앱을 만드는 두 가지 방법을 제공합니다.

![시작 페이지 — LLM 앱을 만들고 플레이그라운드에서 사용해 보세요. 빨간색 윤곽선이 두 옵션을 모두 표시합니다](/help/assets/guide-infrastructure/create-options.png)

| | **[!UICONTROL 플레이그라운드에서 시도]** | **[!UICONTROL LLM 앱 만들기]** |
|---|---|---|
| 사용 대상 | 웹 사이트에서 빌드한 테스트 준비 앱으로 몇 분 안에 경험을 탐색할 수 있습니다. | 소유한 저장소에서 앱을 빌드합니다. |
| 다음을 제공합니다. | 앱 이름, 웹 사이트 URL, AEM 프로그램 및 환경 및 데이터 영역. | [!DNL Cloud Manager], 앱 이름, AEM 환경 및 데이터 영역에 저장소 두 개가 추가되었습니다. 해당 환경에서 [사용 권한](/help/guides/permissions.md#own-repositories)도 필요합니다. |
| 저장소 | Adobe이 [!DNL GitHub]에서 만들고 호스팅합니다. 공동 작업자를 초대하여 작업할 수 있습니다. | [!DNL GitHub], [!DNL GitHub Enterprise], [!DNL GitLab], [!DNL Bitbucket] 또는 [!DNL Azure DevOps]의 저장소입니다. |
| 액션 | Adobe은 일반적으로 30~40분 내에 웹 사이트를 분석하고, 작업을 생성하고, 검토하고, 앱을 스테이지에 자동으로 배포합니다. | 앱 페이지에서 작업 생성을 시작하거나 직접 작업을 만든 다음 검토하고 배포합니다. |

UI는 플레이그라운드를 샌드박스 환경으로 설명합니다. 프로덕션 웹 사이트, 애플리케이션 및 기존 구성은 변경되지 않습니다. 아직 플레이그라운드 앱을 고유한 저장소로 이동할 수 없습니다. [자신의 저장소로 이동](#move-to-your-own-repositories)을 참조하십시오.

## 플레이그라운드 앱 만들기 {#playground}

1. 시작 페이지에서 **[!UICONTROL 플레이그라운드에서 시도]**&#x200B;를 선택합니다. 또한 자신의 저장소가 있는 앱의 페이지에서 **앱 만들기** 옆에 있는 메뉴에서 **[!UICONTROL 플레이그라운드 앱 만들기]**&#x200B;를 선택할 수도 있습니다.
1. **[!UICONTROL LLM 앱 이름]**&#x200B;을 입력하십시오. *Frescopa Coffee*&#x200B;와 같이 브랜드 또는 경험을 식별하는 이름을 사용하십시오.
1. 브랜드 제품, 서비스 또는 고객 작업을 나타내는 공개 웹 사이트의 **[!UICONTROL 웹 사이트 URL]**&#x200B;을(를) 입력하십시오(예: `https://frescopa.coffee/`). 플랫폼은 이 웹 사이트를 분석하여 앱의 작업을 생성합니다. 분석 권한이 있는 웹 사이트를 사용합니다.
1. **[!UICONTROL 이 앱을 관리할 수 있는 사용자는 누구입니까?]**&#x200B;에서 앱이 속한 **[!UICONTROL AEM 프로그램]** 및 **[!UICONTROL AEM 환경]**&#x200B;을 선택하십시오. AEM 프로그램 및 환경은 변경되지 않습니다.
1. **[!UICONTROL Application Insights 데이터 영역]**&#x200B;에서 **[!UICONTROL 미국(US)]** 또는 **[!UICONTROL 유럽(EU)]**&#x200B;을 선택하세요.
1. **[!UICONTROL 앱 만들기]**&#x200B;를 선택합니다.

![LLM 앱 만들기 — 앱 이름, 웹 사이트 URL, 선택한 AEM 프로그램 및 AEM 환경(이름 마스킹된), 데이터 영역이 있는 플레이그라운드 앱 세부 정보. 빨간색 윤곽선은 이 앱을 관리할 수 있는 사용자를 나타냅니다.](/help/assets/guide-infrastructure/playground-app-details.png)

>[!IMPORTANT]
>
>앱을 만든 후에는 AEM 프로그램, AEM 환경 및 Application Insights 데이터 영역을 변경할 수 없습니다. 영역은 앱의 Application Insights 데이터가 저장되는 위치를 결정합니다.

앱을 만들지 않고 나가려면 **[!UICONTROL 취소]**&#x200B;를 선택한 다음 **[!UICONTROL 취소]**&#x200B;를 선택하십시오.

### 플레이그라운드가 준비될 때까지 대기 {#playground-setup}

앱 페이지에는 작업 영역 설정 및 작업 빌드부터 테스트 환경을 빌드까지 현재 단계로 **[!UICONTROL 플레이그라운드를 설정하고 있습니다]**&#x200B;이(가) 표시됩니다. 설치는 보통 30-40분 정도 소요됩니다. 페이지에서 나갈 수 있습니다. 백그라운드에서 설정이 계속됩니다.

설정 중에 플랫폼은

1. 앱의 저장소를 생성하고 위젯 사이트를 연결합니다.
1. 웹 사이트를 분석하고 앱에 대한 고객 작업을 식별합니다.
1. 메타데이터, 테스트가 포함된 핸들러 및 위젯과 같은 작업을 생성합니다.
1. 생성된 작업을 검토하고 앱을 스테이지에 배포합니다.

설치가 실패하면 **[!UICONTROL 설치가 완료되지 않았습니다]**&#x200B;의 메시지를 읽고 **[!UICONTROL 다시 시도]**&#x200B;를 선택하십시오. 페이지에서 진행률을 확인할 수 없으면 백그라운드에서 설치를 계속합니다. **[!UICONTROL 다시 확인]**&#x200B;을 선택하세요. 페이지에 **[!UICONTROL 앱이 스테이지에 배포되지 않았습니다]**. [작업을 검토하고](/help/guides/creating-actions.md#review-generated-actions) [앱을 직접 배포하세요](/help/guides/deploy-your-app.md).

>[!IMPORTANT]
>
>생성된 처리기는 웹 사이트의 대표적인 샘플 데이터를 사용합니다. 플레이그라운드는 앱을 프로덕션 API, 라이브 인벤토리, 결제 서비스 또는 예약 시스템에 연결하지 않습니다.

### 플레이그라운드 사용 {#use-the-playground}

설정이 완료되면 앱 페이지에 **시작 경로** 및 **플레이그라운드 사용 방법**&#x200B;이 표시됩니다.

![플레이그라운드 앱 페이지 — 실행 경로, 테스트 환경 링크, 위젯 미리 보기를 사용하여 생성된 작업 및 배포, 빨간색 윤곽선 표시 URL 복사, 작업 관리 및 배포](/help/assets/guide-infrastructure/playground-home.png)

1. **앱을 테스트하고 팀원과 링크를 공유하세요.** **[!UICONTROL URL 복사]**&#x200B;를 선택하여 앱의 Stage MCP 서버 URL인 **[!UICONTROL 테스트 환경]** 링크를 복사합니다. 이 앱을 사용하여 [ChatGPT](/help/guides/test-in-chatgpt.md) 또는 [Cloud](/help/guides/test-in-claude.md)에서 앱을 테스트하고 팀과 공유하세요. 테스트 지침을 보려면 **[!UICONTROL 지침 보기]**&#x200B;를 선택하십시오.
1. **회원님을 위해 만든 액션 및 위젯을 확인하세요.** 각 카드에는 위젯에 대한 작업 및 미리 보기가 표시됩니다. 작업을 열거나 편집하거나 새 작업을 추가하려면 **[!UICONTROL 작업 관리]**&#x200B;를 선택하십시오. [생성된 작업 검토](/help/guides/creating-actions.md#review-generated-actions)를 참조하십시오.
1. **앱을 사용자 지정하고 변경 내용을 배포합니다.** 처리기 리포지토리에서 비즈니스 논리를 변경하거나 위젯 리포지토리에서 UI를 변경한 다음 **[!UICONTROL 배포]**&#x200B;를 선택합니다. 도움이 필요하면 **[!UICONTROL 사용자 지정 가이드]**&#x200B;를 선택하십시오. [생성된 처리기 사용자 지정](/help/guides/customize-handler.md) 및 [생성된 위젯 사용자 지정](/help/guides/widgets.md)을 참조하십시오.

### 플레이그라운드 리포지토리에서 작업 {#playground-repository-access}

Adobe은 [!DNL GitHub]에서 플레이그라운드 앱 저장소를 호스팅합니다. 이를 사용하려면 앱의 **[!UICONTROL 설정]**&#x200B;을 연 다음 **[!UICONTROL 일반]**&#x200B;을 여세요. **[!UICONTROL 저장소 액세스]**&#x200B;에서:

1. **[!UICONTROL GitHub 사용자 이름]**&#x200B;을(를) 입력하십시오. 공동 작업자가 조직에 속해 있을 필요는 없습니다.
1. **[!UICONTROL 액세스]**&#x200B;에서 **[!UICONTROL 편집 가능]** 또는 **[!UICONTROL 보기 가능]**&#x200B;을 선택합니다.
1. **[!UICONTROL 초대]**&#x200B;를 선택합니다.

![앱 설정 — 마스크된 저장소 이름이 있는 저장소 섹션, GitHub 사용자 이름, 액세스 및 초대 컨트롤이 요약된 저장소 액세스](/help/assets/guide-infrastructure/playground-repository-access.png)

각 초대는 두 저장소에 대한 액세스 권한을 부여합니다. 앱에는 최대 10명의 공동 작업자가 있을 수 있습니다. 위의 **[!UICONTROL 저장소]** 섹션에는 저장소가 나열됩니다. 이러한 저장소는 앱을 만든 후에는 변경할 수 없습니다.

### 자신의 저장소로 이동 {#move-to-your-own-repositories}

**Launch에 대한 경로**&#x200B;이(가) **마이그레이션**, **플랫폼에 제출** 및 **라이브로 이동**&#x200B;됩니다. 플레이그라운드 앱을 자체 저장소로 마이그레이션할 수는 아직 없습니다. 지금 소유한 저장소로 이동하려면 [자신의 저장소를 사용하여 앱을 만듭니다](#your-own-repositories). 플랫폼은 여전히 웹 사이트에서 해당 작업을 생성합니다. 앱 이동에 대한 도움말은 AEM 지원 센터에 문의할 수도 있습니다.

## 자체 저장소를 사용하여 앱 만들기 {#your-own-repositories}

시작 페이지에서 **[!UICONTROL LLM 앱 만들기]**&#x200B;를 선택합니다. 자신의 저장소가 있는 앱의 페이지에서 **앱 만들기** 옆에 있는 메뉴에서 **[!UICONTROL 새 앱 만들기]**&#x200B;를 선택할 수도 있습니다. **[!UICONTROL LLM 앱 만들기]** 마법사에는 다음 세 단계가 있습니다.

**응용 프로그램 세부 정보→ 위젯 인프라 설정→ 작업 인프라 설정.**

[!DNL LLM Apps]이(가) Adobe 계정을 사용하여 [!DNL Cloud Manager]을(를) 통해 저장소에 도달합니다. [!DNL GitHub] 앱을 설치하지 않습니다.

### 시작하기에 앞서 {#own-repositories-prerequisites}

- 앱이 속할 AEM 환경의 앱을 관리할 수 있는 권한: 해당 [!DNL Cloud Manager] 프로그램 액세스, **개발자** 역할, [!DNL App Builder] 권한 및 환경의 **AEM 관리자** 멤버십. [앱을 만들고 관리할 수 있는 권한](/help/guides/permissions.md)을 참조하세요.
- 동일한 [!DNL Cloud Manager] 프로그램에 있는 두 개의 저장소, 즉 작업 처리기와 위젯에 대한 저장소가 있습니다. git 호스트가 생성한 README만 포함된 저장소를 포함하여 빈 저장소는 문제가 없습니다.
- 두 저장소 [이(가) 개인 저장소로 Cloud Manager에 추가됨](https://experienceleague.adobe.com/ko/docs/experience-manager-cloud-manager/content/managing-code/external-repositories)&#x200B;(소유권이 확인됨) 및 상태 **준비**. [!DNL Cloud Manager]은(는) 쓸 수 있어야 합니다. 읽기 전용 액세스 토큰으로는 충분하지 않습니다.

직접 호스트하는 저장소만 나열됩니다. [!DNL Cloud Manager]에서 Adobe이 호스팅하는 저장소는 지원되지 않습니다.

#### 위젯 저장소는 Edge Delivery Services 사이트입니다. {#widget-repository-is-an-eds-site}

위젯은 [!DNL Edge Delivery Services]&#x200B;(EDS) 사이트에서 제공되며 위젯 저장소에 해당 사이트의 코드가 보관됩니다. 위젯 리포지토리가 EDS 사이트에 속하는지, 아니면 속하는지 확인합니다. 두 가지 방법으로 하나를 설정할 수 있습니다.

- **자체 Git을 사용하는 모든 Git 공급자** [!DNL Cloud Manager]에서 EDS 사이트를 만들고 **고유한 Git 가져오기**&#x200B;를 사용하여 저장소에 연결합니다. 그런 다음 [!DNL Cloud Manager]은(는) 저장소의 코드를 사이트에 동기화합니다. 마법사를 시작하기 전에 이 작업을 수행하십시오. [Git 가져오기](https://www.aem.live/developer/byo-git)를 참조하세요.
- **AEM 코드 동기화를 사용하는 [!DNL GitHub] 리포지토리입니다.** [Edge Delivery Services 자습서](https://www.aem.live/developer/tutorial)와 같이 EDS 사이트를 직접 설정합니다. 마법사는 저장소의 유효성을 검사한 후 AEM 코드 동기화 설치 및 액세스 확인 과정을 안내합니다.

위젯 단계에서는 적용되는 사례를 감지합니다. [위젯 인프라 설정](#set-up-the-widget-infrastructure)을 참조하세요.

>[!TIP]
>
>회사에 이미 EDS 사이트가 있더라도 [!DNL LLM Apps] 위젯에 대해 별도의 EDS 사이트를 만드십시오.

>[!NOTE]
>
>빈 저장소의 경우 유효성 검사가 초기 프로젝트 파일을 기록합니다. **[!UICONTROL 저장소 유효성 검사]**&#x200B;를 선택하기 전에 이 앱에 사용할 저장소를 선택하십시오.

### 작업 인프라 설정

작업 리포지토리에는 LLM 플랫폼이 작업을 호출할 때 실행되는 서버측 처리기와 테스트가 포함되어 있습니다.

1. **[!UICONTROL Cloud Manager 프로그램]**&#x200B;에서 작업 리포지토리가 포함된 프로그램을 선택합니다.
2. **[!UICONTROL Cloud Manager 저장소]**&#x200B;에서 작업 저장소를 선택합니다. 누락된 경우 **[!UICONTROL Cloud Manager으로 이동]**&#x200B;하여 [!DNL Cloud Manager]에 추가한 다음 목록을 새로 고치십시오.
3. **[!UICONTROL 저장소 유효성 검사]**&#x200B;를 선택합니다. 유효성 검사는 Adobe LLM 앱 보일러판으로 빈 저장소를 초기화합니다. 기존 저장소에는 호환되는 작업 프로젝트가 있어야 합니다.
4. **[!UICONTROL 리포지토리 유효성 검사]**&#x200B;가 나타나면 **[!UICONTROL 다음 단계]**&#x200B;를 선택하십시오.

![작업 인프라 설정 - Cloud Manager 프로그램 및 저장소를 선택하고 저장소의 유효성을 검사했습니다](/help/assets/guide-infrastructure/action-repository.png)

플랫폼은 생성된 작업 코드를 이 저장소의 분기로 푸시합니다. **[!UICONTROL 검토됨으로 표시]**&#x200B;을 선택하면 분기가 병합됩니다. [작업 만들기](/help/guides/creating-actions.md)를 참조하세요.

### 위젯 인프라 설정 {#set-up-the-widget-infrastructure}

위젯은 제품 카드나 예약 양식과 같은 작업에 첨부된 선택적 시각적 응답입니다. EDS(Edge Delivery Services)는 위젯 저장소를 사용하는 사이트에서 이러한 템플릿을 제공합니다.

1. **[!UICONTROL 위젯 원본]**&#x200B;에서 **[!UICONTROL 수동으로 위젯 저장소 선택]**&#x200B;을(를) 선택합니다.

   ![위젯 인프라 설정 - 수동으로 위젯 저장소 선택을 통한 위젯 원본](/help/assets/guide-infrastructure/widget-source.png)

2. **[!UICONTROL Cloud Manager 프로그램]**&#x200B;은(는) 작업 리포지토리의 프로그램이므로 변경할 수 없습니다.
3. **[!UICONTROL Edge Delivery Services 저장소]**&#x200B;에서 위젯 저장소를 선택합니다. 작업 저장소를 선택하지 마십시오.
4. **[!UICONTROL 저장소 유효성 검사]**&#x200B;를 선택합니다. 유효성 검사는 AEM 보일러판으로 빈 저장소를 초기화합니다. 기존 저장소는 호환되는 EDS 프로젝트여야 합니다.

다음에 발생하는 사항은 위젯 저장소를 호스팅하는 위치에 따라 다릅니다.

#### 다른 공급자의 위젯 저장소(고유한 Git 가져오기) {#widget-repository-byog}

[!DNL GitLab], [!DNL Bitbucket], [!DNL Azure DevOps] 또는 [!DNL GitHub Enterprise]에 있는 저장소의 경우 유효성 검사에서 [!DNL Cloud Manager]이(가) 리포지토리에 연결된 EDS 사이트를 찾습니다. 마법사가 **[!UICONTROL Edge Delivery Services 사이트]** 아래에 사이트를 표시합니다.

![위젯 인프라 설정 — 위젯 리포지토리의 유효성을 검사했으며 Cloud Manager이 이 워크플로를 &#x200B;](/help/assets/guide-infrastructure/widget-repository.png)에 동기화하는 Edge Delivery Services 사이트

[!DNL Cloud Manager]은(는) 저장소의 코드를 해당 사이트에 동기화하므로 AEM 코드 동기화가 필요하지 않습니다. **[!UICONTROL 다음 단계]**&#x200B;를 선택합니다.

유효성 검사에서 사이트가 연결되어 있지 않다고 보고하면 **Bring Your Own Git**&#x200B;을(를) 사용하여 저장소를 [!DNL Cloud Manager]의 EDS 사이트에 연결한 다음 다시 유효성을 검사하십시오. [Git 가져오기](https://www.aem.live/developer/byo-git)를 참조하세요.

#### GitHub의 위젯 저장소 {#widget-repository-github}

[!DNL GitHub] 리포지토리는 AEM 코드 동기화를 사용하여 해당 코드를 게시합니다. 유효성 검사 후 마법사에 **[!UICONTROL AEM 코드 동기화 설치]**&#x200B;가 표시됩니다. [!DNL LLM Apps], AEM 사이트 액세스 및 DA 쓰기 액세스에 동일한 Adobe 계정을 사용합니다.

##### AEM 사이트 액세스 설정 {#aem-site-access}

**새로 설치:** **[!UICONTROL AEM 코드 동기화 설치]**&#x200B;를 선택하고 위젯 저장소에 액세스 권한을 부여합니다. 설치 확인 페이지에서 설치 마법사를 완료하여 자신을 사이트 관리자로 추가합니다.

**기존 EDS 사이트:** AEM 코드 동기화 설치를 유지하고 선택한 위젯 리포지토리를 포함하는지 확인합니다. 기존 사이트 관리자에게 `https://tools.aem.live/tools/user-admin/index.html/?org=<org>&site=<site>`에서 AEM 사용자 관리자를 열고 `admin` 역할이 있는 Adobe 계정을 추가하도록 요청하십시오. 코드 동기화를 다시 설치할 필요가 없습니다.

`<org>` 및 `<site>`을(를) AEM 조직 및 사이트 이름으로 바꾸십시오. 사이트 관리자가 이러한 값을 확인할 수 있습니다.

##### DA 쓰기 액세스 권한 부여 {#da-write-access}

새 사이트와 기존 사이트 모두에 대해 DA 조직 관리자에게 다음 작업을 요청합니다.

1. `https://da.live/config#/<org>/`에서 DA 구성을 열고 `<org>`을(를) 사이트의 콘텐츠를 저장하는 DA 조직으로 바꿉니다.
2. **권한** 시트를 엽니다. 없으면 **[!UICONTROL 시트 추가]**&#x200B;를 선택하고 이름을 `permissions`로 지정한 다음 열 머리글 **경로**, **그룹** 및 **작업**&#x200B;을 추가하십시오. **댓글** 열을 추가하여 각 규칙을 설명할 수도 있습니다.
3. 사이트의 모든 콘텐츠에 대해 Adobe 계정 쓰기 액세스 권한을 부여하는 행을 추가합니다. 사이트의 콘텐츠 경로는 **path**&#x200B;에, Adobe 계정 이메일은 **groups**&#x200B;에, `write`은(는) **actions**&#x200B;에 사용하십시오. 구성을 저장합니다.

   ![그룹 열의 계정 예제와 작업 열의 쓰기 액세스 권한을 보여주는 사용 권한 시트](/help/assets/guide-infrastructure/da-write-permissions.png)

   스크린샷은 가상의 계정을 사용합니다. `widget-author@example.com`을(를) Adobe 계정 전자 메일로 바꾸고 조직 전체의 `/ + **` 예 대신 사이트의 콘텐츠 경로를 사용하십시오. `CONFIG` 행은 구성 관리자용이므로 콘텐츠 액세스 권한을 부여하기 위해 변경할 필요가 없습니다.

AEM 사이트 역할은 DA에 쓰기 액세스 권한을 부여하지 않습니다. 조직 전체의 쓰기 액세스 권한은 필요하지 않습니다.

DA 권한 구성에 대한 자세한 내용은 [권한 및 보안](https://www.aem.live/docs/ew/administering/permissions)을 참조하세요.

##### AEM 설정의 유효성 검사 {#validate-aem-setup}

1. [!DNL LLM Apps]&#x200B;(으)로 돌아가서 **[!UICONTROL AEM 설정 유효성 검사]**&#x200B;를 선택합니다.
2. **[!UICONTROL AEM 설치 확인]**&#x200B;이 나타나면 **[!UICONTROL 다음 단계]**&#x200B;를 선택합니다.

유효성 검사가 실패하면 메시지에 따라 [AEM 사이트 액세스](#aem-site-access) 또는 [DA 쓰기 액세스](#da-write-access)를 확인한 다음 다시 확인하십시오.

>[!NOTE]
>
>마법사에서 **[!UICONTROL Cloud Manager Edge Delivery Services 사용]**&#x200B;을(를) **[!UICONTROL 준비 중]**(으)로 표시하고 선택을 허용하지 않습니다. 수동 위젯 저장소 옵션을 사용합니다.

## 앱 세부 정보 입력 {#app-details}

마지막 마법사 단계는 **[!UICONTROL 앱 세부 정보]**&#x200B;입니다.

1. **[!UICONTROL LLM 앱 이름]**&#x200B;을 입력하십시오. *Frescopa Coffee*&#x200B;와 같이 브랜드 또는 경험을 식별하는 이름을 사용하십시오.
2. **[!UICONTROL 이 앱을 관리할 수 있는 사용자는 누구입니까?]**&#x200B;에서 **[!UICONTROL AEM 프로그램]**&#x200B;은(는) 작업 저장소의 프로그램입니다. 여기서는 변경할 수 없습니다.
3. **[!UICONTROL AEM 환경]**&#x200B;에서 앱이 속한 환경을 선택합니다. 앱은 이 환경에서 사용 권한을 상속받습니다. 사용자는 이 환경의 작성자 또는 게시를 위한 **AEM 관리자** 프로필의 **[!UICONTROL 사용자]** 아래에 나열되고 조직의 **개발자** 역할과 [!DNL App Builder] 액세스 권한도 있는 경우 앱을 관리할 수 있습니다. 이러한 요구 사항을 충족하는 환경만 나열됩니다. [앱을 만들고 관리할 수 있는 권한](/help/guides/permissions.md)을 참조하세요.
4. **[!UICONTROL Application Insights 데이터 영역]**&#x200B;에서 **[!UICONTROL 미국(US)]** 또는 **[!UICONTROL 유럽(EU)]**&#x200B;을 선택하세요.
5. **[!UICONTROL 앱 만들기]**&#x200B;를 선택합니다.

>[!IMPORTANT]
>
>앱을 만든 후에는 AEM 프로그램, AEM 환경 및 Application Insights 데이터 영역을 변경할 수 없습니다. 영역은 앱의 Application Insights 데이터가 저장되는 위치를 결정합니다.

앱을 연결해도 AEM 프로그램 또는 환경에서 아무것도 변경되지 않습니다.

사용 가능한 AEM 프로그램이 없는 경우 관리자에게 액세스 권한을 요청하십시오. 프로그램 로드가 실패하면 **[!UICONTROL 프로그램 로드 다시 시도]**&#x200B;를 선택하십시오. 적합한 환경이 없는 경우 관리자에게 [앱을 만들고 관리할 수 있는 권한](/help/guides/permissions.md#own-repositories)에 설명된 누락된 액세스 권한을 요청하십시오.

마법사는 앱 페이지를 만든 후 엽니다. 앱을 만드는 동안 작업 생성을 **시작하지**&#x200B;합니다. 앱 페이지에서 시작하십시오.

나중에 저장소를 확인하려면 앱의 **[!UICONTROL 설정]**&#x200B;을 엽니다. **[!UICONTROL 저장소]** 섹션에는 각 저장소의 프로그램 및 이름과 Bring Your Own Git을 사용하는 위젯 저장소의 경우 해당 EDS 사이트 및 원본이 표시됩니다. 앱이 생성된 후에는 저장소를 변경할 수 없습니다.

![앱 설정 — 연결된 사이트 및 원본을 포함하여 표준 및 Edge Delivery Services 저장소가 있는 저장소 섹션](/help/assets/guide-infrastructure/settings-repositories.png)

Adobe LLM 앱 [!DNL GitHub] 앱으로 이전에 만든 앱은 기존 리포지토리에서 계속 작동합니다.

## 다음 단계

- **플레이그라운드 앱:** [테스트 링크를 사용하여 &#x200B;](#use-the-playground)한 다음 [처리기를 사용자 지정](/help/guides/customize-handler.md) 및 [위젯](/help/guides/widgets.md)합니다.
- **리포지토리가 있는 앱:** [작업 만들기](/help/guides/creating-actions.md)를 사용하여 웹 사이트를 분석하거나 직접 작업을 만듭니다.

액션 메타데이터, 핸들러, 위젯 및 배포된 MCP 서버 간의 관계에 대해서는 [앱이 함께 연결되는 방법](/help/guides/app-architecture.md)을 참조하십시오.
