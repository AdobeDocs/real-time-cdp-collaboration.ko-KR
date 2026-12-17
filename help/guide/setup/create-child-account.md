---
title: 상위 및 하위 계정
description: 설정 중에 상위를 선택하여 Real-Time CDP Collaboration에서 하위 계정을 만듭니다.
badgeBeta: label="Beta" type="Informative"
hide: true
source-git-commit: a4472f168be02d0206a0ccf650eb5f550d17dfaf
workflow-type: tm+mt
source-wordcount: '551'
ht-degree: 1%
---

# 상위 및 하위 계정 {#parent-and-child-accounts}

설치하는 동안 상위를 선택하여 Real-Time CDP Collaboration의 기존 계정에 새 계정을 연결합니다.

## 계정 관계 {#account-relationship-concepts}

하위 계정을 만들면 Collaboration에서 선택한 상위 계정에 자동으로 연결합니다. 상위 및 하위 계정은 광고주 또는 게시자로서의 역할이 아닌 계정 간의 관계를 설명합니다.

일반적인 소매 미디어 네트워크 설정에서 네트워크는 게시자 계정을 상위로 사용합니다. 그 브랜드는 광고주 계정을 어린이로 사용한다.

## 사전 요구 사항 {#prerequisites}

조직에서 하위 계정 생성에 액세스할 수 있는지 확인합니다. 이 기능은 선택한 조직에서만 사용할 수 있습니다.

Collaboration에서 계정 설정 워크플로우를 열 수 있는지 확인합니다. 일반적인 액세스 지침은 [액세스 제어 개요](/help/guide/permissions/overview.md)를 참조하십시오.

상위로 사용할 조직의 기존 Collaboration 계정을 식별합니다. [알려진 제한 사항](#known-limitations)에 따라 모든 공동 작업자 유형을 선택할 수 있습니다.

## 하위 계정 만들기 {#create-a-child-account}

[계정 설정 워크플로](/help/guide/setup/onboard-account.md#set-up-account)를 엽니다. **[!UICONTROL 세부 정보]**&#x200B;에서 **[!UICONTROL 계정 이름]**&#x200B;을 입력하고 **[!UICONTROL 역할]** 및 **[!UICONTROL 업종]**&#x200B;을(를) 선택하십시오.

그런 다음 **[!UICONTROL 상위 계정]**&#x200B;에서 식별한 계정을 선택합니다.

![계정 설정의 세부 정보 단계에 상위 계정 필드에서 선택한 기존 계정이 표시됩니다.](../../assets/setup/create-child-account/select-parent-account.png)

일치 키를 구성할 필요가 없습니다. 부모를 선택하면 **[!UICONTROL 키 일치]** 단계가 사라집니다. 하위 계정을 만들면 하위 계정이 상위 항목에서 일치 키와 사용 사례를 상속합니다.

나머지 필수 계정 세부 정보를 완료한 다음 **[!UICONTROL 완료]**&#x200B;를 선택합니다. 확인 대화 상자에서 하위 계정이 성공적으로 생성되었음을 확인합니다.

![내 계정 탭에 새 하위 계정 프로필과 계정을 만든 알림이 표시됩니다.](../../assets/setup/create-child-account/child-account-created.png)

## 상위 연결 찾기 {#find-the-account-connection}

상위 항목에 대한 연결을 찾으려면 먼저 하위 계정으로 전환합니다.

그런 다음 **[!UICONTROL 연결]**&#x200B;을 열고 **[!UICONTROL 내 연결]**&#x200B;을 선택하세요. 설정 중에 선택한 계정 이름으로 상위 항목을 찾습니다.

![하위 계정의 내 연결 탭에 활성 상태의 상위 계정 카드와 연결 보기 작업이 표시됩니다.](../../assets/setup/create-child-account/parent-account-in-my-connections.png)

연결 세부 정보를 열려면 **[!UICONTROL 연결 보기]**&#x200B;를 선택하십시오. 자세한 내용은 [연결 보기](/help/guide/connect/manage-connections.md#view-connection)를 참조하십시오.

## 하위 계정 찾기 {#view-and-filter-accounts}

이름별로 하위 계정을 찾으려면 먼저 상위 계정으로 전환합니다.

그런 다음 **[!UICONTROL 연결]**&#x200B;을 열고 **[!UICONTROL 내 연결]**&#x200B;을 선택하세요. **[!UICONTROL 기존 연결]**&#x200B;에서 하위 계정을 찾습니다.

![부모 계정의 기존 연결 섹션에 활성 상태의 자식 계정 카드와 연결 보기 작업이 표시됩니다.](../../assets/setup/create-child-account/child-account-in-existing-connections.png)

연결 세부 정보를 열려면 **[!UICONTROL 연결 보기]**&#x200B;를 선택하십시오.

## 알려진 제한 사항 {#known-limitations}

하위 계정을 만들거나 해당 관계를 관리할 때는 다음과 같은 제한이 적용됩니다.

* 하위 계정을 다른 하위 계정의 상위로 사용할 수 없습니다.
* 각 하위 계정에는 하나의 상위 계정만 있을 수 있습니다.
* 기존 계정을 상위 계정에 할당하여 하위 계정으로 변환할 수 없습니다.
* 하위 계정에서 상위 관계를 제거할 수 없습니다.

## 다음 단계 {#next-steps}

하위 계정을 만든 후 적절한 연결을 통해 상위 계정 대상자에게 액세스 권한을 부여할 수 있습니다. 부여에서 대상 빌드를 허용하는 경우 공유 대상을 사용하여 하위 계정에서 새 대상을 작성할 수도 있습니다. 조직에서 직접 활성화에 액세스할 수 있는 경우 별도로 설정할 수 있습니다.

* [상위 계정 대상에 대한 액세스 권한 부여](/help/guide/setup/virtual-audience-access.md#share-an-audience)
* [공유 대상자 찾기 및 사용](/help/guide/setup/virtual-audience-access.md#find-and-use-shared-audiences)
* [직접 활성화 사전 요구 사항 확인](/help/guide/destinations/direct-audience-activation.md#prerequisites)
* [대상 구성 및 관리](/help/guide/destinations/manage-destinations.md)
