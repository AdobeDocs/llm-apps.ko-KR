---
title: 앱 배포
description: LLM 앱 UI를 사용하여 Adobe LLM 앱을 스테이징 및 프로덕션에 배포하는 방법에 대해 알아봅니다.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '486'
ht-degree: 0%
---

# 앱 배포 {#deploy-your-app}

>[!IMPORTANT]
>
>LLM 앱은 모든 AEM Sites Cloud Service 고객이 자체 앱을 개발하고 관리할 수 있습니다. 계량이 시작되면 각 앱 호출은 고객의 AEM Sites 콘텐츠 요청에 계산됩니다. Adobe은 계량 시행 전 계량 요율과 시작 날짜를 발표합니다.

생성된 작업을 검토하거나 연결된 리포지토리에 고유한 처리기 코드를 푸시한 후에는 [!DNL LLM Apps]에서 앱을 배포합니다. 생성된 작업의 경우 배포하기 전에 생성된 작업을 검토하고 병합합니다.

**이 안내서에서:** 앱을 스테이지에 배포하고, 배포 결과를 확인하고, 테스트를 위해 MCP 서버 URL을 복사하는 방법에 대해 알아봅니다. 테스트가 성공한 후 프로덕션에 배포합니다.

리포지토리를 사용하여 앱을 배포하려면 [앱을 변경할 수 있는 권한](/help/guides/permissions.md#own-repositories)이 필요합니다. 앱에 **[!UICONTROL 읽기 전용]**&#x200B;이 표시되면 **[!UICONTROL 배포]**&#x200B;를 사용할 수 없습니다. [읽기 전용 앱](/help/guides/permissions.md#read-only)을 참조하세요.

## 배포 시작

앱 세부 정보 페이지를 열고 **[!UICONTROL 배포]**&#x200B;를 선택합니다.

대상 환경을 선택한 다음 **[!UICONTROL 배포]**&#x200B;를 선택하십시오.

핸들러가 [앱 변수](/help/guides/app-variables.md)를 사용하는 경우 배포하기 전에 대상 환경에 대해 처리기를 구성하십시오. 추가, 업데이트 또는 삭제된 변수는 이 배포에 적용됩니다. 단계 및 프로덕션은 독립적인 값을 갖습니다.

![배포 — 대상 환경 선택](/help/assets/guide-onboarding-agent/deploy-stage.png)

배포는 다음 네 단계를 실행합니다.

1. **준비 중** — 앱을 배포하는 데 필요한 구성을 검색합니다.
2. **배포 시작** — 백그라운드 배포 프로세스를 시작합니다.
3. **앱 빌드** — 종속성을 설치하고 최신 저장소 코드를 빌드합니다.
4. **게시** — [!DNL Adobe I/O Runtime]에 앱을 게시합니다.

>[!NOTE]
>
>작업에 UI에 메타데이터가 있지만 저장소에 일치하는 핸들러 파일이 없는 경우 배포에서 해당 작업을 계속 등록합니다. 호출에서는 실제 코드를 추가할 때까지 기본 스텁 처리기를 사용합니다.

## 성공적인 배포 후

모든 단계가 완료되면 대화 상자에 **[!UICONTROL 배포가 성공함]**&#x200B;이 표시됩니다.

대화 상자를 닫으려면 **[!UICONTROL 닫기]**&#x200B;를 선택합니다. 앱 세부 정보 페이지에서 **[!UICONTROL 앱 테스트]**&#x200B;로 스크롤합니다.

![앱 세부 정보 — MCP 서버 URL 복사](/help/assets/guide-onboarding-agent/app-mcp-url.png)

배포된 각 환경에는 MCP 서버 URL이 표시됩니다. **[!UICONTROL URL 복사]**&#x200B;를 선택하고 대상 LLM 플랫폼에서 플러그 인이나 커넥터를 만드는 데 사용합니다.

**배포 기록** 섹션에는 마지막 10개의 배포가 표시됩니다.

![배포 기록](/help/assets/guide-deploy/deployment-history.png)

각 행에는 대상 **환경**(단계 또는 프로덕션), **상태**(성공 또는 실패) 및 **배포 날짜**&#x200B;가 표시됩니다. 테이블을 사용하여 배포 날짜를 추적하고 최신 배포가 성공했는지 확인하십시오.

## 구성 변경 사항 배포

작업 메타데이터, 앱 페이지의 **[!UICONTROL 가시성]** 전환, 인증, 앱 변수 및 Analytics 설정에 대한 변경 사항은 해당 환경에 대한 다음 배포에 적용됩니다. 설정을 저장해도 배포된 MCP 서버가 자체적으로 업데이트되지 않습니다.

항상 타겟 환경을 확인합니다. Stage에 배포하면 프로덕션에 동일한 변경 사항이 배포되지 않습니다.

앱이 Analytics 런타임 또는 SDK 요구 사항을 충족하지 않는 경우 재배포하기 전에 [기존 앱을 업그레이드](/help/guides/upgrade-existing-app.md)하십시오.

## 다음 단계

- [배포된 앱을 ChatGPT 플러그 인으로 테스트합니다](/help/guides/test-in-chatgpt.md).
- [배포된 앱을 클라우드 커넥터로 테스트합니다](/help/guides/test-in-claude.md).
- [앱의 이벤트를 Adobe Analytics 또는 Customer Journey Analytics에 보냅니다](/help/guides/analytics-setup.md).
