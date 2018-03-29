## Google Admob Mediation
* 구글 애드몹의 미디에이션 중 하나의 애드 네트워크(Ad Network)로 구성할 수 있다.

## Step 1 : 준비
* [프로젝트 설정](https://github.com/gomfactory/AdPie-Android-SDK/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%84%A4%EC%A0%95)을 통해 광고 연동을 위한 준비를 한다.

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
* [AdPieBanner.java](https://github.com/gomfactory/AdPie-Android-SDK/blob/master/AdPieSample/app/src/main/java/com/gomfactory/adpie/mediation/google/AdPieBanner.java) : 구글 미디에이션을 위한 띠배너용 CustomEvent 클래스
* [AdPieBannerEventForwarder.java](https://github.com/gomfactory/AdPie-Android-SDK/blob/master/AdPieSample/app/src/main/java/com/gomfactory/adpie/mediation/google/AdPieBannerEventForwarder.java) : 구글 미디에이션에 띠배너 이벤트 알림을 위한 클래스
* [AdPieInterstitial.java](https://github.com/gomfactory/AdPie-Android-SDK/blob/master/AdPieSample/app/src/main/java/com/gomfactory/adpie/mediation/google/AdPieInterstitial.java) : 구글 미디에이션을 위한 전면배너용 CustomEvent 클래스
* [AdPieInterstitialEventForwarder.java](https://github.com/gomfactory/AdPie-Android-SDK/blob/master/AdPieSample/app/src/main/java/com/gomfactory/adpie/mediation/google/AdPieInterstitialEventForwarder.java) : 구글 미디에이션에 전면배너 이벤트 알림을 위한 클래스
* 위의 4개의 클래스는 `com.gomfactory.adpie.mediation.google` 패키지에 위치하고 있으며, 개발중인 앱 프로젝트에 복사를 진행한다.

## Step 4 : 미디에이션 등록(Custom Event)
* 아래의 절차대로 진행을 해야 하며, 자세한 사항은 [Custom Event](https://support.google.com/admob/answer/3083407?ctx=tltp&hl=ko) 를 확인한다.
* 1) [애드몹](https://apps.admob.com) 사이트 통해 로그인을 한다.
* 2) **수익올리기(Monetize)** 탭을 클릭한다.
* 3) **모든 앱(All apps)** 중에서 업데이트하려는 앱을 선택한다.
* 4) 수정하려는 광고 단위의 오른쪽에 있는 **조정(Mediation)** 열의 링크를 클릭한다.
* 5) **+ 새 광고네트워크(New ad network)** 버튼을 클릭한다.
* 6) **+ 맞춤 이벤트(Custom event)** 버튼을 클릭한다.
* 7) **Class Name**, **Label**, **Parameter**(AdPie_Slot_ID)를 입력한다.

> Class Name 정보에는 `com.gomfactory.adpie.mediation.google.AdPieBanner` 또는 `com.gomfactory.adpie.mediation.google.AdPieInterstitial` 를 입력한다.

> Label 정보에는 보고서용으로 입력한다. (추후 변경불가)

> Parameter 정보에는 AdPie에서 발급받은 **Slot ID**를 입력한다. 

![Custom Event](https://github.com/gomfactory/AdPie-Android-SDK/wiki/image/android_sdk_mopub_customevent.png)

* 8) **계속(Continue)** 버튼을 클릭한다.
* 9) eCPM 및 국가별 설정을 한다.
* 10) **저장(Save)** 버튼을 클릭한다.