### DiffableDataSource 초기화를 어떻게 할까
1. init 메서드 내에서 작업을 해준다.
```swift
    override init(nibName nibNameOrNil: String?, bundle nibBundleOrNil: Bundle?) {
        tableViewDataSource = UITableViewDiffableDataSource<Int, BlockModel>(tableView: blockTableView) { (tableView, indexPath, model) -> UITableViewCell? in
            let cell = tableView.dequeueReusableCell(withIdentifier: "BlockTableViewCell", for: indexPath)
            cell.textLabel?.text = model.title
            
            return cell
        }
        super.init(nibName: nil, bundle: nil)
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

**1번의 경우** <br/>
대부분 viewDidLoad 단계에서 설정되는데 datasource만 init의 단계에서 설정되니 코드가 가독성이 떨어진다고 느낌. <br/>
하지만 크랙 가능성이 없어 안정적임.<br/>
<br/>
**2번의 경우** <br/>
메서드의 순서에 따라 크랙이 날 가능성이 있지만 코드가 읽기가 쉬워짐 <br/>
<br/>
안정적인 것을 우선으로 하는 것이 좋아보임.