1. Performance test
2. Load test
3. Stress test
4. JMeter is a software that can perform load test.
5. a test plan(測試計劃) can be viewed as a container for running tests
6. a test plan defines what to test and how to go about it
7. 測試計劃是對已配置的本地或遠程服務器(或客戶端)的請求集執行的具體說明
8. a complete test plan consists of one or more elements such as thread groups, login controllers, sample-generating controllers, listeners, timers, and configuration elements.
9. A test plan must have at least one thread group.
10. test plan node -- is where the real test plan is kept
11. Workbench(工作臺) node -- it simply provides a place to temporarily store test elements while not in use, for copy/paste purposes
12. elements can be added to a test plan by right-clicking on the Test Plan node.
13. 使用JMeter可以進行: 配置, 執行測試計劃及結果分析.
14. 線程組: 不同的測試計劃元素的組合, 測試計劃的核心, 控制著基本核心參數
15. 採樣器(samplers): 用於發送請求到不同類型的服務器
16. sampler是每一個測試計劃的基本元素, 一切都是圍繞著採樣器而工作: 採樣器通過執行請求(基於配置的請求), 這些請求產生一個或多個響應, 後續將被分析
17. 邏輯控制器(Logic Controllers): 允許配置一個線程組內不同採樣器的執行順序
18. 監聽器(Listeners): 提供不同方式查看由採樣器請求產生的結果
19. 定時器(Timers): 定義請求之間的等待時間, 如果不指定, JMeter會在一個請求完成之後立即執行下一個請求, 沒有等待時間
20. 斷言(Assertions): 通過驗證採樣器請求產生響應, 來驗證測試計劃的有效性, 基本類似于單元測試斷言, 用來測試被測試應用程序的響應質量
21. 配置節點(Configuration nodes): 通過配置節點, 可以將不同參數傳遞給sampler
22. 前置處理器(Pre processors): 在採樣器執行前, 前置處理器被執行, 可以從響應中提取變量, 這些變量後續將通過配置元素被採樣器使用
23. 後置處理器(Post processors): 取樣器被執行后被觸發執行的元素, 可用於解析響應數據, 提取變量, 以便後續使用.
24. 測試元素執行順序: 1-配置節點--->2-前置處理器--->3-定時器--->4-取樣器--->5-後置處理器(只在有結果可以的情況下可用)--->6-斷言(只在有結果可以的情況下可用)--->7-監聽器(只在有結果可以的情況下可用)
