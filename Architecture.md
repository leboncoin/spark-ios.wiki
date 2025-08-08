Since the version [0.17.0](https://github.com/leboncoin/spark-ios/releases/tag/0.17.0), Spark using a multi-repositories solution to manage theming, component, common code and demo app.

You can see all our repositories on this [list](https://github.com/orgs/leboncoin/repositories?q=spark-ios+sort%3Aname-asc).

There is five types of repositories :

- **spark-ios** : import latest version of theming and all components packages. Contains also the demo app. _(Public repository)_
- **spark-ios-common** : contains the common code using by two or more repositories. _(Public repository)_
  - The code which should not be accessible by our customers is protected by **@\_spi annotation**.
- **spark-ios-component-XYZ** : Spark component in SwiftUI and UIKit. _(Public repositories)_
- **spark-ios-sparkans** : macOS application to manage and test Spark. _(Private repository)_
- **spark-ios-template** : repository template used for creating a component. _(Private template)_

---

Each packages on repositories contains (except [spark-ios](https://github.com/leboncoin/spark-ios) repository) :

- **Source/Core** : source code (for SwiftUI & UIKit)
- **Source/Testing** : mock and mock extension using by the unit and snapshot testing
- **Tests/SnapshotTests** : snapshot tests
- **Tests/UnitTests** : unit tests
