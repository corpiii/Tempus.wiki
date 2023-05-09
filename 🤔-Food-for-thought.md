### DiffableDataSource 초기화를 어떻게 할까
1. init 메서드 내에서 작업을 해준다.
```swift
    override init(nibName nibNameOrNil: String?, bundle nibBundleOrNil: Bundle?) {
        super.init(nibName: nil, bundle: nil)
        tableViewDataSource = generateDataSource()
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
```

2. 강제언래핑 주고 viewDidLoad에서 작업한다.

```swift
    private var tableViewDataSource: UITableViewDiffableDataSource<Int, BlockModel>!
    override func viewDidLoad() {
        super.viewDidLoad()
        
        self.tableViewDataSource = generateDataSource()
    }
```

1번의 경우 코드가 가독성이 떨어지지만 크랙 가능성이 없어 안정적임.<br/>
2번의 경우 메서드의 순서에 따라 크랙이 날 가능성이 있지만 코드가 읽기가 쉬워짐
<br/><br/>
안정적인 것을 우선으로 하는 것이 좋아보임.