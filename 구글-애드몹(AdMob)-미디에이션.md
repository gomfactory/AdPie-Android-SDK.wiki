## Google AdMob Mediation
* 구글 애드몹의 미디에이션 중 하나의 애드 네트워크(Ad Network)로 구성할 수 있다.

## Step 1 : Custom Event 클래스 추가
* [AdPieBannerLoader.java](https://github.com/gomfactory/AdPie-Android-SDK/blob/master/AdPieSample/app/src/main/java/com/google/ads/mediation/adpie/AdPieBannerLoader.java) : 애드파이 호출을 위한 띠배너용 클래스
* [AdPieInterstitialLoader.java](https://github.com/gomfactory/AdPie-Android-SDK/blob/master/AdPieSample/app/src/main/java/com/google/ads/mediation/adpie/AdPieInterstitialLoader.java) : 애드파이 호출을 위한 전면배너용 클래스
* [AdPieRewardedAdLoader.java](https://github.com/gomfactory/AdPie-Android-SDK/blob/master/AdPieSample/app/src/main/java/com/google/ads/mediation/adpie/AdPieRewardedAdLoader.java) : 애드파이 호출을 위한 리워드 비디오용 클래스
* [AdPieMediationAdapter.java](https://github.com/gomfactory/AdPie-Android-SDK/blob/master/AdPieSample/app/src/main/java/com/google/ads/mediation/adpie/AdPieMediationAdapter.java) : 구글 미디에이션을 위한 CustomEvent 클래스

* 위의 4개의 클래스는 `com.google.ads.mediation.adpie` 패키지에 위치하고 있으며, 개발중인 앱 프로젝트에 복사를 진행한다.

## Step 2 : 미디에이션 등록(Custom Event)
* 아래의 절차대로 진행을 해야 하며, 자세한 사항은 [Custom Event](https://support.google.com/admob/answer/3083407?ctx=tltp&hl=ko) 를 확인한다.
* 1) [애드몹](https://apps.admob.com) 사이트 통해 로그인을 한다.
* 2) 사이드바에서 **미디에이션**을 클릭한다.
* 3) 미디에이션 그룹의 이름을 클릭한다. 
* 4) 폭포식 구조 광고 소스 표의 **맞춤 이벤트** 추가를 클릭한다.
* 5) 이벤트를 설명하는 라벨을 입력한다.
* 6) 이 맞춤 이벤트에 사용할 수동 eCPM을 입력한다.
* 7) **계속**을 클릭한다.
* 8) 각 광고 단위의 **클래스 이름(필수)** 및 **매개변수(선택사항)** 를 입력한다.

> Class Name 정보에는 패키지명을 포함하여 `com.google.ads.mediation.adpie.AdPieMediationAdapter` 와 같이 클래스 명을 입력한다.

> Parameter(선택사항) 정보에는 AdPie에서 발급받은 **Media ID**와 **Slot ID**를 `{"app_id":"Insert_Media_ID", "slot_id":"Insert_Slot_ID"}` 형식으로 입력한다. 

![Custom Event](https://github.com/gomfactory/AdPie-Android-SDK/wiki/image/android_sdk_admob_customevent2.png)
* 9) **완료** 버튼을 클릭한다.
* 10) **저장** 버튼을 클릭한다.