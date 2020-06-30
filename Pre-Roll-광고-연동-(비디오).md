## Step 1 : 준비
* [프로젝트 설정](https://github.com/gomfactory/AdPie-Android-SDK/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%84%A4%EC%A0%95)을 통해 광고 연동을 위한 준비를 한다.
* [사이트](http://my.adpies.com) 에서 매체를 등록하여 Media ID 를 발급받고, 슬롯을 등록하면서 슬롯유형을 `Pre-roll` 로 선택하고 Slot ID 를 발급받는다.

## Step 2 : 레이아웃 XML에 슬롯 지정
* 아래와 같이 레이아웃 XML 에 비디오 광고뷰 (`VideoAdView`)를 기존 컨텐츠의 비디오뷰 영역과 겹치도록 한다.
```xml
    <FrameLayout
        android:id="@+id/container"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="0.5"
        android:background="@color/black">

        <com.gomfactory.adpie.sdk.videoads.VideoAdView
            android:id="@+id/video_adview"
            android:layout_width="match_parent"
            android:layout_height="match_parent">
        </com.gomfactory.adpie.sdk.videoads.VideoAdView>

        <VideoView
            android:id="@+id/video_view"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:alpha="0"
            android:layout_gravity="center">
        </VideoView>

    </FrameLayout>
```

## Step 3 : 광고 요청과 표출
* SDK 초기화를 하지 않았다면, [사이트](http://my.adpies.com)에서 발급받은 Media ID를 입력하여 초기화를 해준다.
* 광고 객체 생성시 Slot ID와 XML에서 생성한 비디오 광고뷰를 넣어준다.
```java
    private PrerollVideoAd prerollVideoAd;
    private VideoAdView videoAdView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // SDK 초기화로 앱실행 1회만 호출한다. (Main Activity 에 필수로 입력한다.)
        AdPieSDK.getInstance().initialize(getApplicationContext(), "AdPie-Media-ID");

        ...

        videoAdView = (VideoAdView) findViewById(R.id.video_adview);

        // 광고 연동을 위한 슬롯 ID와 비디오 광고뷰를 필수로 입력한다.
        prerollVideoAd = new PrerollVideoAd(this, "AdPie-Slot-ID", videoAdView);
        prerollVideoAd.load();
    }
```
## 광고 리스너 사용
* 광고 요청에 대한 이벤트를 수신할 수 있다.
```java
    prerollVideoAd.setAdListener(new PrerollVideoAd.AdListener() {
        @Override
        public void onAdLoaded() {
            // 광고 표출 성공 후 이벤트 발생
            if (prerollVideoAd.isLoaded()) {
                prerollVideoAd.show();
            }
        }

        @Override
        public void onAdFailedToLoad(int errorCode) {
            // 광고 요청 또는 표출 실패 후 이벤트 발생
            // error message -> AdPieError.getMessage(errorCode)
            playCustomVideo();
        }

        @Override
        public void onAdClicked() {
           // 광고 클릭 후 이벤트 발생
        }
    });
```

## 동영상 광고 재생 리스너 사용
* 동영상 광고 재생에 대한 이벤트를 받을 수 있다.
```java
    prerollVideoAd.setVideoAdPlaybackListener(new VideoAdPlaybackListener() {

        @Override
        public void onVideoAdStarted() {
            // 동영상 광고 시작 알림
        }

        @Override
        public void onVideoFinished(FinishState finishState) {

            switch (finishState) {
                case ERROR: // 동영상 광고 오류
                case SKIPPED: // 동영상 광고 건너뜀
                case COMPLETED: // 동영상 광고 시청완료
                    playCustomVideo();
                    break;
            }
        }
    });
```
## 광고 타겟팅
* 타겟팅 적용으로 보다 높은 수익을 얻을 수 있다.
* 형태 : 성별, 위치, 나이 또는 출생일(YYYY)
```java
    TargetingData targetingData = new TargetingData.Builder()
                                      .setGender(TargetingData.Gender.MALE)
                                      .setAge(30)
                                      .setYearOfBirthday(1970)
                                      .build();
    // 광고 요청시 타겟팅 정보를 넣어준다.
    prerollVideoAd.load(targetingData);
```

## 에러코드
* [에러코드](https://github.com/gomfactory/AdPie-Android-SDK/wiki/%EC%97%90%EB%9F%AC%EC%BD%94%EB%93%9C) 를 통해 광고 실패에 대한 이유를 알 수 있다.

## 샘플 코드
* 샘플 프로젝트 [download](https://github.com/gomfactory/AdPie-Android-SDK/archive/master.zip) 를 통해 샘플 코드를 확인할 수 있다.