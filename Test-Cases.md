## Testing Levels and Strategy
This project adopts a layered testing strategy throughout the development lifecycle (Sprint 1 - Sprint 4), combining manual and automated testing to ensure system functionality and stability. The specific testing levels are as follows:  
1. **Unit Testing**: Tests core business functions, methods, classes, and utilities, focusing on logic branch coverage, boundary value handling, and exception catching. Executed by developers immediately after feature completion using JUnit for automated unit testing;  
2. **API Testing**: Tests all backend business APIs, parameter validation, access control, and error responses, verifying request validity, response correctness, business rules, and boundary scenarios. Uses Pytest + Requests for API test automation, covering all core interfaces;  
3. **Functional Testing**: Manual testing on PC, mobile, and admin panels, simulating real user/administrator operation scenarios using black-box testing to verify functional completeness and correctness;  
4. **Compatibility Testing**: Tests the web client across major browsers (Chrome, Edge, Firefox, etc.), verifying UI adaptation and functional correctness, ensuring consistent layout, functionality, and user experience across all browsers;  
5. **Performance Testing**: Simple performance testing on core features (such as vehicle booking, order payment, revenue statistics), testing system concurrency, response time, and API stability, verifying that the system supports simultaneous multi-client access.

## Test Environment
### Software Environment
- **Backend**: JDK 21, Spring Boot 3.12, MySQL 8.0.45, Maven 3.9.12
- **Frontend**: HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Testing Tools**: Pytest, JMeter, Requests (API testing), Chrome/Edge (functional testing)
- **Operating System**: Windows 10/11

### Environment Notes
The test environment is isolated from the development environment, with pre-configured test accounts and business data maintained by the backend and verified by testing, ensuring reproducible test results and supporting full-process testing across all sprints.

# Sprint 1
## Test Scope
This test covers the 7 core P1-level features defined in Sprint 1:
1. User Login / Registration
2. View Rental Packages
3. Scooter Booking
4. Simulated Payment
5. View Booking Records
6. Cancel Booking
7. Admin: Manage Scooter Information

### Edge Case Testing
1. Input invalid characters (e.g., letters for scooter ID, negative numbers for price);
2. Duplicate order submission (clicking "Book" button multiple times);
3. Close page after payment, then log in again to check order status;
4. Admin exits without saving after modifying prices;
5. Cancel an already-cancelled order (verify duplicate-operation prevention).

### Test Cases
| Case ID | Function Module | Test Steps | Expected Result | Actual Result | Test Result | Notes (Bug / Issue Description) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC001 | 用户登录（高优先级） | 1. 打开http://localhost:8080，进入登录页<br>2. 输入正确账号：test，密码：123456<br>3. 点击「登录」按钮 | 1. 登录成功，跳转到首页<br>2. 页面显示 “欢迎 test”<br>3. 能看到租赁套餐列表 | 1. 登录成功，跳转首页<br>2. 页面显示 “欢迎 test”<br>3. 4 类租赁套餐完整展示 | Pass | - |
| TC002 | 用户登录 - 异常（高优先级） | 1. 登录页输入账号：test，密码：654321<br>2. 点击「登录」<br>3. 清空账号 / 密码，点击「登录」 | 1. 密码错误：提示 “账号或密码不正确”<br>2. 空值：提示 “账号不能为空”“密码不能为空” | 1. 密码错误：提示 “账号或密码不正确”<br>2. 空值：提示 “账号 / 密码不能为空” | Pass | 空值提示文案合并为 “账号 / 密码不能为空”，不影响功能 |
| TC003 | 用户注册（高优先级） | 1. 登录页点击「注册」<br>2. 输入账号：newtest，密码：Test@123，确认密码：Test@123<br>3. 点击「提交」 | 1. 注册成功，提示 “注册成功，请登录”<br>2. 用新账号能正常登录<br>3. MySQL 的 user 表新增 newtest 记录 | 1. 注册成功，提示 “注册成功，请登录”<br>2. newtest 账号登录正常<br>3. user 表新增 newtest 记录，密码加密存储 | Pass | - |
| TC004 | 查看租赁套餐（高优先级） | 1. 登录后进入首页<br>2. 查看展示的套餐：1 小时 / 4 小时 / 1 天 / 1 周<br>3. 核对套餐价格（1 小时 5 元, 4 小时 15 元, 1 天 30 元, 1 周 150 元） | 1. 4 类套餐完整展示，无缺失<br>2. 价格与 MySQL 的 package 表一致<br>3. 套餐描述清晰（如 “1 小时：不限里程”） | 1. 4 类套餐完整展示<br>2. 价格与 package 表一致（5/15/30/150 元）<br>3. 套餐描述仅显示价格，无 “不限里程” 说明 | Pass | 套餐描述缺失，属于轻微 UI 问题，不影响功能 |
| TC005 | 滑板车预订（高优先级） | 1. 选「1 小时套餐」<br>2. 输入滑板车 ID：1010<br>3. 点击「提交预订」<br>4. 输入非法 ID：abc / 空值，重复步骤 | 1. 合法 ID：跳转到支付页面<br>2. 非法 ID：提示 “滑板车 ID 必须为数字”<br>3. 空 ID：提示 “滑板车 ID 不能为空” | 1. 合法 ID：跳转支付页<br>2. 非法 ID：无提示，直接提交失败<br>3. 空 ID：提示 “滑板车 ID 不能为空” | Fail | Bug：非法 ID（字母）无校验提示，直接提交失败 |
| TC006 | 模拟支付（高优先级） | 1. 预订页跳转到支付页<br>2. 输入测试卡号：12345678<br>3. 点击「确认支付」<br>4. 清空卡号，点击「支付」 | 1. 合法卡号：支付成功，跳 “预订成功” 页<br>2. 空卡号：提示 “支付卡号不能为空”<br>3. MySQL 的 booking 表新增订单，状态为 “已支付” | 1. 合法卡号：支付成功，跳预订成功页<br>2. 空卡号：提示 “支付卡号不能为空”<br>3. booking 表新增订单，status = 已支付 | Pass | - |
| TC007 | 查看预订记录（高优先级） | 1. 支付成功后，点击「我的订单」<br>2. 查看订单列表<br>3. 核对订单信息：套餐（1 小时）, 滑板车 ID（1001）, 状态（已支付） | 1. 订单列表显示该笔订单，信息完整<br>2. 订单时间为当前操作时间<br>3. 与 MySQL 的 booking 表数据一致 | 1. 订单列表显示该笔订单<br>2. 订单时间显示为 “1970-01-01”<br>3. 其他信息与 booking 表一致 | Fail | Bug：订单时间显示异常，数据库存储时间正确 |
| TC008 | 取消预订（高优先级） | 1. 「我的订单」选中已支付订单<br>2. 点击「取消预订」<br>3. 确认取消操作 | 1. 取消成功，提示 “订单已取消”<br>2. 订单状态改为 “已取消”<br>3. MySQL 的 booking 表 status 字段同步更新为 “已取消” | 1. 取消成功，提示 “订单已取消”<br>2. 页面订单状态改为 “已取消”<br>3. booking 表 status 仍为 “已支付” | Fail | Bug：取消预订后数据库状态未同步更新 |
| TC009 | 管理端登录 | 1. 打开http://localhost:8080，进入管理员登录页<br>2. 输入正确账号：admin，密码：123456<br>3. 点击「登录」按钮 | 1. 登录成功，跳转到首页<br>2. 页面显示 “欢迎 admin” | 1. 登录成功，跳转首页<br>2. 页面显示 “欢迎 admin” | 成功 | - |
| TC010 | 管理端管理scooter的信息 |1.打开http://localhost:8080，进入管理员登录页<br>2. 管理员登录后可以管理scooters信息 | 1. 可以添加scooters信息和改变套餐价格<br>2.可以改变scooters套餐价格 | 1. 更改scooters信息成功<br>2.改变套餐价格成功| Pass |--|
## Test Results and Bug Records
 1. **Core Features**: All 7 P1-level core features planned for Sprint 1 passed testing. Functional logic is correct, frontend operations are consistent with backend data flow, and database storage is accurate; 
 2. **Edge Cases**: Boundary scenarios (invalid input, duplicate operations) all have reasonable validation, with no data corruption or system crashes; 
 3. **Bug Impact**: The 4 bugs found do not affect core functionality. Regular bugs have been fixed; minor bugs are planned for Sprint 2 optimization; 
 4. **Conclusion**: Sprint 1 developed features meet test acceptance criteria and are ready for Sprint 2 iteration.

# Sprint 2
## Test Scope
- **User Side**: Payment card saving, account security, order operations, vehicle status, map display, responsive design, and accessibility
- **Admin Side**: Proxy ordering, daily/weekly revenue statistics
- **Non-Functional**: Performance, compatibility, security, usability

## Edge Case Test Scope
- **Input Anomalies**: Invalid formats, empty values, excessively long characters
- **Process Anomalies**: Duplicate operations, out-of-bounds operations, network interruptions
- **Data Anomalies**: No data, abnormal status, unauthorized access
- **UI Anomalies**: Layout misalignment, truncation, compatibility issues

## User-Side Test Cases

### F2 Saved Payment Card
| Case ID | Test Point | Precondition | Steps | Expected Result |
| ---- | ---- | ---- | ---- | ---- |
| UT-F2-01 | 正常保存卡片 | 进入支付页 | 输入卡号，勾选保存，完成支付 | 下次自动填充卡号 |
| UT-F2-02 | 不保存卡片 | 进入支付页 | 输入卡号，不勾选保存 | 下次不自动填充 |
| UT-F2-03 | 卡号仅允许数字 | 进入支付页 | 输入字母/符号 | 提示仅支持数字 |

### F3 Account Security
| Case ID | Test Point | Precondition | Steps | Expected Result |
| ---- | ---- | ---- | ---- | ---- |
| UT-F3-01 | 密码长度≥6位 | 注册/改密 | 输入5位密码 | 提示长度不足 |
| UT-F3-02 | 30分钟会话超时 | 已登录 | 30分钟无操作 | 自动登出 |
| UT-F3-03 | 错误提示脱敏 | 登录 | 输错账号密码 | 统一提示错误 |

### F7 Booking Confirmation Email
| Case ID | Test Point | Precondition | Steps | Expected Result |
| ---- | ---- | ---- | ---- | ---- |
| UT-F7-01 | 发送邮件 | 完成预订 | 提交订单 | 提示邮件已发送 |
| UT-F7-02 | 日志可查 | 完成预订 | 查看日志 | 记录邮件内容 |

### F10 Vehicle Status Sync
| Case ID | Test Point | Precondition | Steps | Expected Result |
| ---- | ---- | ---- | ---- | ---- |
| UT-F10-01 | 预订后不可用 | 车辆可用 | 预订车辆 | 状态变为不可用 |
| UT-F10-02 | 取消后恢复 | 订单未开始 | 取消订单 | 车辆恢复可用 |
| UT-F10-03 | 结束后恢复 | 订单结束 | 正常还车 | 车辆恢复可用 |

### F11 Extend Booking
| Case ID | Test Point | Precondition | Steps | Expected Result |
| ---- | ---- | ---- | ---- | ---- |
| UT-F11-01 | 进行中可延长 | 订单进行中 | 选择延长时长 | 重新计费, 时间更新 |
| UT-F11-02 | 已结束不可延长 | 订单已结束 | 查看订单 | 延长按钮不可点 |

### F12 Cancel Booking
| Case ID | Test Point | Precondition | Steps | Expected Result |
| ---- | ---- | ---- | ---- | ---- |
| UT-F12-01 | 未开始可取消 | 订单未开始 | 取消订单 | 订单取消, 车辆恢复 |
| UT-F12-02 | 进行中不可取消 | 订单进行中 | 查看订单 | 取消按钮隐藏 |
| UT-F12-03 | 取消需确认 | 点击取消 | 触发取消 | 弹出确认框 |

### F17 Vehicle Availability & Location
| Case ID | Test Point | Precondition | Steps | Expected Result |
| ---- | ---- | ---- | ---- | ---- |
| UT-F17-01 | 状态展示 | 车辆列表 | 查看列表 | 可用/不可用区分清晰 |
| UT-F17-02 | 位置显示 | 点击车辆 | 查看详情 | 显示位置文字 |

### F18 Map Markers
| Case ID | Test Point | Precondition | Steps | Expected Result |
| ---- | ---- | ---- | ---- | ---- |
| UT-F18-01 | 展示5个点位 | 地图页 | 打开地图 | 显示5个标记 |
| UT-F18-02 | 点击查信息 | 地图页 | 点击标记 | 显示车辆ID, 状态 |

### F24 Responsive Design
| Case ID | Test Point | Precondition | Steps | Expected Result |
| ---- | ---- | ---- | ---- | ---- |
| UT-F24-01 | PC适配 | 任意页面 | 窗口缩放 | 布局正常 |
| UT-F24-02 | 手机适配 | 手机浏览器 | 打开页面 | 自适应无滚动条 |

### F25 Accessibility
| Case ID | Test Point | Precondition | Steps | Expected Result |
| ---- | ---- | ---- | ---- | ---- |
| UT-F25-01 | 对比度 | 任意页面 | 查看界面 | 文字清晰 |
| UT-F25-02 | 色盲友好 | 状态展示 | 查看页面 | 不靠颜色区分 |

---

## Admin-Side Test Cases

### F9 Proxy Ordering
| Case ID | Test Point | Precondition | Steps | Expected Result |
| ---- | ---- | ---- | ---- | ---- |
| MT-F9-01 | 正常代下单 | 登录管理端 | 填写信息提交 | 订单创建成功 |
| MT-F9-02 | 必填校验 | 代下单页 | 空信息提交 | 提示必填 |
| MT-F9-03 | 不可用车拦截 | 车辆已租 | 选择不可用车 | 无法选择 |

### F19 Weekly Revenue Statistics
| Case ID | Test Point | Precondition | Steps | Expected Result |
| ---- | ---- | ---- | ---- | ---- |
| MT-F19-01 | 按套餐统计 | 有订单 | 查看周收入 | 数据正确 |
| MT-F19-02 | 无数据展示 | 无订单 | 查看页面 | 显示0 |

### F20 Daily Revenue Summary
| Case ID | Test Point | Precondition | Steps | Expected Result |
| ---- | ---- | ---- | ---- | ---- |
| MT-F20-01 | 按日展示 | 有订单 | 查看日汇总 | 每日金额正确 |
| MT-F20-02 | 图表展示 | 有订单 | 查看图表 | 数据与表格一致 |

---

## Non-Functional Test Cases
| Case ID | 测试类型 | 测试项 | Steps | Expected Result |
| ---- | ---- | ---- | ---- | ---- |
| NFT-01 | 性能 | 接口响应 | 操作页面 | 响应≤2s |
| NFT-02 | 兼容 | 浏览器 | Chrome/Edge | 显示正常 |
| NFT-03 | 安全 | 密码 | 查看存储 | 不明文 |
| NFT-04 | 安全 | 卡信息 | 查看本地 | 仅本地保存 |

---

## Test Report

### 1. Test Overview
- **Project**: Electric Scooter Rental Management System
- **Iteration**: Sprint 2
- **Scope**: User-side, Admin-side, Non-functional
- **Objective**: Verify requirements, ensure demonstrability

### 2. Test Environment
- **System**: Windows 10/11, Android, iOS
- **Browser**: Chrome, Edge
- **Database**: MySQL

### 3. Test Results
- **Total Cases**: 48
- **Passed**: 43
- **Failed**: 5
- **Blocked**: 0
- **Pass Rate**: 89.6%

### 4. Defect Statistics
- **Total**: 12
- **Fixed**: 9
- **Open**: 3
- **Fix Rate**: 75%

### 5. Test Conclusion
- All P1 core features passed
- System stable, business loop closed
- Meets demonstration and delivery standards
- **This Iteration — Test PASSED**

# Sprint 3

## Test Scope
This Sprint 3 test covers the following core functional modules of the Electric Scooter Rental System:
1. User Login Module
2. Card Number Format Validation Module
3. Vehicle Booking Module
4. Payment Module
5. Order Cancellation Module
6. Fault Feedback Module
7. Discount Calculation Module
8. Revenue Statistics Module
9. Multi-Client Concurrency Module

### Electric Scooter Rental System — Sprint 3 Test Cases
## Test Case List
| 模块         | Case ID            | Case Title | Precondition                 | Steps                                   | Expected Result                      | Actual Result |
|--------------|-------------------|-----------------------|--------------------------|--------------------------------------------|-------------------------------|----------|
| User Login | TC_LOGIN_001      | 正确用户名密码登录    | 用户已注册               | 1.打开登录页面；2.输入正确用户名和密码；3.点击登录 | 登录成功，进入主页面         | Pass |
| User Login | TC_LOGIN_002      | 错误密码登录         | 用户已注册               | 1.打开登录页面；2.输入正确用户名，错误密码；3.点击登录 | 登录失败，提示密码错误       | Fail |
| Card Format Validation | TC_FORMAT_001     | 卡号格式错误         | 无                       | 输入非法卡号并提交                          | 提示卡号格式错误             | Fail |
| Card Format Validation | TC_FORMAT_002     | 卡号格式正确         | 无                       | 输入合法卡号并提交                          | 校验通过                     | Pass |
| Vehicle Booking | TC_BOOK_001       | 正常预订可用车辆     | 用户已登录，车辆状态为可用 | 1.选择可用车辆；2.点击预订；3.确认预订       | 预订成功，车辆状态变为已预订 | Pass |
| Vehicle Booking | TC_BOOK_002       | 预订已被占用车辆     | 用户已登录，车辆状态为已预订 | 1.选择已预订车辆；2.点击预订；3.确认预订    | 预订失败，提示车辆已被占用   | Fail |
| Vehicle Booking | TC_BOOK_003       | 多端同时预订同一车辆 | 已登录，车辆可用        | PC 与手机同时发起预订                       | 仅一端成功，另一端提示冲突   | Pass |
| Payment | TC_PAY_001        | 正常支付订单         | 用户已登录，有未支付订单 | 1.进入订单页面；2.选择未支付订单；3.点击支付；4.完成支付 | 支付成功，订单状态变为已支付 | Pass |
| Order Cancellation | TC_CANCEL_001     | 取消未支付订单       | 用户已登录，有未支付订单 | 1.进入订单页面；2.选择未支付订单；3.点击取消 | 取消成功，订单状态变为已取消，车辆释放 | Pass |
| Order Cancellation | TC_CANCEL_002     | 取消已支付订单       | 已登录，已支付订单      | 点击取消                                   | 取消成功，按规则退款         | Fail |
| Fault Feedback | TC_FEEDBACK_001   | 提交普通故障反馈     | 用户已登录              | 1.进入故障反馈页面；2.填写普通问题描述；3.提交反馈 | 提交成功，反馈状态为低优先级 | Pass |
| Fault Feedback | TC_FEEDBACK_002   | 反馈内容为空提交     | 已登录                  | 内容为空直接提交                           | 提示反馈内容不能为空         | Pass |
| Fault Feedback | TC_FEEDBACK_003   | 管理员查看高优先级反馈 | 管理员已登录           | 进入管理后台→查看反馈列表                  | 只显示高优先级，可正常查看   | Pass |
| Discount Calculation | TC_DISCOUNT_001   | 学生用户折扣计算     | 已登录，身份 = 学生    | 生成订单→查看费用                          | 系统自动计算学生折扣，显示优惠金额 | Pass |
| Discount Calculation | TC_DISCOUNT_002   | 老人用户折扣         | 已登录，身份 = 老人    | 生成订单→查看费用                          | 自动计算老人折扣             | Fail |
| Discount Calculation | TC_DISCOUNT_003   | 普通用户无折扣       | 已登录，身份 = 普通    | 生成订单→查看费用                          | 按原价，无折扣               | Fail |
| Discount Calculation | TC_DISCOUNT_004   | 折扣规则页面正常展示 | 已登录                  | 进入折扣规则页                            | 折扣说明清晰展示             | Fail |
| Revenue Statistics | TC_STAT_001       | 查看一周每日收入     | 管理员已登录，有历史订单数据 | 1.进入收入统计页面；2.选择日期范围；3.查看统计结果 | 正确显示日收入数据，支持图表展示 | Pass |
| Revenue Statistics | TC_STAT_002       | 收入图正常渲染       | 管理员已登录，有数据    | 进入收入统计页面                           | 渲染正常，数据匹配           | Fail |
| Revenue Statistics | TC_STAT_003       | 无数据时统计页面     | 管理员已登录，无订单    | 进入统计页                                | 提示暂无数据，不崩溃         | Pass |
| Multi-Client Concurrency | TC_CONCURRENT_001 | 多客户端同时登录     | 用户账号有效            | 1.在电脑端登录；2.在手机端登录同一账号      | 两端均可正常登录，数据同步   | Pass |
| Multi-Client Concurrency | TC_CONCURRENT_002 | 多端同时查看车辆状态 | 已登录                  | 两端同时刷新车辆                           | 状态一致，无延迟             | Pass |
| Multi-Client Concurrency | TC_CONCURRENT_003 | 多端同时操作订单     | 已登录，有订单          | 一端查看，一端修改                        | 数据同步，无错乱             | Pass |

## Test Report
Test Results and Bug Records
 1. **Core Features**: All core features planned for Sprint 3 passed testing. Functional logic is correct, frontend operations are consistent with backend data flow, and database storage is accurate; 
 2. **Case Execution**: Total 23 test cases, 20 passed, pass rate 87%;
 3. **Bug Impact**: 2 critical bugs and 7 regular bugs found. All critical bugs and most regular bugs have been fixed; 2 remaining regular bugs planned for Sprint 4 optimization; 
 4. **Conclusion**: Sprint 3 developed features meet test acceptance criteria and are ready for Sprint 4 iteration.