# view update 문제
```swift
DispatchQueue.main.async {

}
```

# Navigation flow에서 backButton 문제

DailyCreate는 Info, TimeDuration으로 두가지 뷰컨으로 값을 받는다.
이 때 TimeDuration시에 완료버튼을 클릭하면 두 뷰컨을 물고 있는 navigationController를 dismiss하게 했었는데

Info뷰의 coordinator, viewModel이 deinit 되지 않고 살아 있던 문제가 있었다.
TimeDuration이 Disappear 할 때 Info 뷰 까지 처리하도록 작업을 하려고 했으나 
뒤로가기 버튼 클릭시 완료상황 처럼 다 처리되어버리는 문제가 발생

뒤로가기 버튼의 backAction에다가 action을 주입하려면 iOS 16 버전부터 사용할 수 있었으므로 버전이 맞지않아 사용할 수 없었다.
하여 leftBarItem에 BarItem을 만들어 사용했다

TimeDuration의 완료버튼을 눌렀을 때와 뒤로가기 버튼을 눌렀을 때를 구분하기 위해
TimeDuration이 가지고 있는 finishDelegate를 상속한 DailyFinishDelegate를 만들어 완전종료, 종료를 구분해서 메서드를 작성해서 해결했다.

# 뷰 조작중에는 타이머가 작동하지 않는 문제
RunLoop