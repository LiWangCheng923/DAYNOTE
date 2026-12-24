# 拾日 DayNote
原生 Kotlin / Compose Android 源码原型，API 26+。
## 编译
Android Studio 打开本目录并同步 Gradle，选择 Build APK；或使用 JDK 17、Gradle 8.9、Android SDK 35 执行 `gradle :app:assembleDebug`。
也可将目录内容上传 GitHub 仓库（包含隐藏的 .github 目录），在 Actions 中运行 Build APK，下载产物 ZIP 并解压 APK。
## 功能
待办与考试增删改、任务完成与恢复、按自然日倒计时、六种强调色、三类桌面组件、纯本地存储。
长按桌面添加组件，点击组件中的待办可完成任务。
## 实现范围与限制
当前为未编译验证的源码原型。为减少依赖，使用 SharedPreferences JSON 和原生 AppWidgetProvider/RemoteViews，而非 Room/Glance。主题为全局强调色，不是完整深色主题；未实现组件独立颜色、透明度、单科选择或单独任务概览。锁屏仅声明 keyguard 类别，是否可添加及交互取决于系统宿主。周期更新由系统调度，不保证午夜准时。考试历史以日期区分，未按具体结束时间归档。组件固定显示有限条目，较小尺寸可能截断。没有通知、网络权限或账号。未进行真机测试。
