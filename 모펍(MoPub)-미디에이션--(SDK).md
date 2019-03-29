## MoPub Mediation
* 모펍(MoPub)의 미디에이션 중 하나의 애드 네트워크(Ad Network)로 구성할 수 있다.
* 지원하는 광고 포맷으로는 배너, 전면배너, 네이티브(이미지)가 있다.

## Step 1 : 준비
* 연동하려는 앱이 MoPub 계정에 등록되어 있으며, MoPub SDK와 연동되어 있어야 한다.
* 연동하려는 앱이 AdPie 계정에 등록되어 있어야 하며, [프로젝트 설정](https://github.com/gomfactory/AdPie-Android-SDK/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%84%A4%EC%A0%95)을 통해 AdPie 광고 연동을 위한 준비를 한다.

## Step 2 : SDK 초기화
* AdPie 광고를 사용하기 위해서는 메인 액티비티에서 SDK 초기화를 꼭 해주어야 한다.
```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // SDK 초기화로 앱실행 1회만 호출한다. (Main Activity 에 필수로 입력한다.)
        AdPieSDK.getInstance().initialize(getApplicationContext(), "AdPie-Media-ID");
    }
```

## Step 3 : Custom Event 클래스 추가
* [AdPieBanner.java](https://github.com/gomfactory/AdPie-Android-SDK/blob/master/AdPieSample/app/src/main/java/com/gomfactory/adpie/mediation/mopub/AdPieBanner.java) : 모펍 미디에이션을 위한 띠배너용 CustomEvent 클래스
* [AdPieInterstitial.java](https://github.com/gomfactory/AdPie-Android-SDK/blob/master/AdPieSample/app/src/main/java/com/gomfactory/adpie/mediation/mopub/AdPieInterstitial.java) : 모펍 미디에이션을 위한 전면배너용 CustomEvent 클래스
* [AdPieNative.java](https://github.com/gomfactory/AdPie-Android-SDK/blob/master/AdPieSample/app/src/main/java/com/gomfactory/adpie/mediation/mopub/AdPieNative.java) : 모펍 미디에이션을 위한 네이티브용 CustomEvent 클래스
* 위의 3개의 클래스는 `com.gomfactory.adpie.mediation.mopub` 패키지에 위치하고 있으며, 개발중인 앱 프로젝트에 복사를 진행한다.

## Step 4 : 미디에이션 등록(Custom Event)
* 아래의 절차대로 진행을 해야 하며, 자세한 사항은 [Networks (Custom SDK Network)](https://developers.mopub.com/publishers/ui/networks/) 를 확인한다.
* 1) [모펍](https://app.mopub.com) 사이트 통해 로그인을 한다.
* 2) **Networks** 탭을 클릭한다.
* 3) **New Network** 버튼을 클릭하여 팝업창을 띄운다.
* 4) **Choose a network** 탭에서 맨 하단까지 스크롤하여 Custom networks > **Custom SDK network** 을 선택하여 이동한다.
* 6) **Network settings** 탭에서 정보를 작성 후 **App & ad Unit** 탭까지 이동한다.
* 7) 앱 리스트 중 적용할 앱의 광고 지면에 **Custom Event Class** 와 **Custom Event Class Data** 를 입력한다.

> Custom Event Class 정보에는 `com.gomfactory.adpie.mediation.mopub.AdPieBanner` 또는 `com.gomfactory.adpie.mediation.mopub.AdPieInterstitial` 또는 `com.gomfactory.adpie.mediation.mopub.AdPieNative` 를 입력한다.

> Parameter 정보에는 AdPie에서 발급받은 **Slot ID** 정보를 JSON 형식으로 {"slotId":"INSERT_YOUR_SLOT_ID"} 으로 입력한다.

![Custom Event](https://github.com/gomfactory/AdPie-Android-SDK/wiki/image/android_sdk_mopub_customevent.png)

* 8) **Save & Close** 버튼을 클릭한다.