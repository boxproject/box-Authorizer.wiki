# 安装私钥APP和员工APP

<u>**box-Authorizer(私钥App)  box-Staff-Manager(员工App)的安装**</u>

​	BOX是一款全开源的软件，所有代码都可以从BOX官方GitHub仓库下载。为方便使用，BOX团队计划将上架私钥APP和员工APP到苹果官方APPStore。企业和个人也可以自行从GitHub社区仓库下载源代码，通过以下方式编译安装本手机端软件。

## 准备工作

### 工具

​	一台可以安装Xcode软件的Mac（可以是Mac book也可以是Mac台式机）、iPhone手机(iOS10以上)、git（推荐SourceTree，开源免费，也可以直接安装git命令行工具）源代码。源代码从以下地址下载：

​	私钥APP：https://github.com/boxproject/box-Authorizer

​	员工APP：https://github.com/boxproject/box-Staff-Manager

### 申请苹果开发者账号

​	企业和个人在编译使用APP的时候，需要向苹果公司官方申请开发者账号。开发者账号对应有证书，证书是验证APP有效性的唯一途径。开发者账号分为以下几种。

**（1）开发者账号分类**

![开发者账号分类](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-26+%E4%B8%8B%E5%8D%885.06.00.png)  

注意：个人账号和公司帐号这两个安装设备的上限是100台，在安装使用由企业编译的私钥APP或员工APP前，需要预先将账号证书安装在手机上；企业级账号没有安装设备上限的限制，也不需要预先安装证书到手机。企业可根据自身规模和需求申请相应开发者账号。

**（2）开发者账号申请**

准备工作：一张开通visa或master功能的信用卡，公司邮箱，公司网站（需与邮箱后缀一致）

1. 打开 Apple 开发者账号申请[链接地址](https://developer.apple.com/programs/)如下：

 ![苹果开发者平台](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8A%E5%8D%8811.29.00.png)



点击Enroll(上图红框中按钮)，进入申请页面：

![What you need to enroll](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8A%E5%8D%8811.42.15.png)



2. 点击Start Your Enrollment,进入下一页面
3. 如果您此时没有登录，会跳转到登录页面先登录您的 Apple ID。之后进入下面的页面：

![Apple ID](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8A%E5%8D%8811.50.30.png)

点击红框内的选项框，可看到如下选项：

![屏幕快照 2018-04-27 上午11.52.24](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8A%E5%8D%8811.52.24.png)

这里分别有**个人账号**、**公司账号**和**企业级账号**的选项，（下面以公司账号为例）选择红框内的Company / Organization，您将看到如下提示：

![屏幕快照 2018-04-27 上午11.55.27](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8A%E5%8D%8811.55.27.png)

4. 这些提示描述了加入公司开发者计划所需要具备的条件，特别注意的是，您的公司必须拥有一个邓白氏码(D-U-N-S? Number)。如果您的公司拥有一个，在后面的步骤中，直接填写即可。如您不清楚，可以点击上图红框中的Check now >，浏览器会为您新建一个窗口／标签，跳转到如下页面：

![屏幕快照 2018-04-27 下午1.50.15](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8B%E5%8D%881.50.15.png)

请按照下面的提示填写相关信息：

![屏幕快照 2018-04-27 下午1.52.55](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8B%E5%8D%881.52.55.png)

![屏幕快照 2018-04-27 下午1.55.48](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8B%E5%8D%881.55.48.png)

5. 完成上面的步骤后，如果您的公司已经拥有邓白氏码，将在一步确认之后，发送到您填写的工作邮箱中；如果没有，可以将这个信息提交到邓白氏公司，经审核后会得到邓白氏码。大概2、3天时间，上海邓白氏分公司会给您打电话，核实您提供的公司信息，他们的工作人员会告知您已经接受了您的申请，请耐心等待14天左右，会把邓白氏码发到您预留的邮箱里。
6. 回到这个页面

![屏幕快照 2018-04-27 上午11.55.27](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8A%E5%8D%8811.55.27.png)

点击Continue，进入下一页，填写相关信息。

7. 由于信息较多，将页面分别截图，并提示填写。

![屏幕快照 2018-04-27 下午2.03.41](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8B%E5%8D%882.03.41.png)

![屏幕快照 2018-04-27 下午2.51.56](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8B%E5%8D%882.51.56.png)8. 以上信息填写完成后，点击红框内的Continue,进入下一页面。 

![屏幕快照 2018-04-27 下午2.53.04](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8B%E5%8D%882.53.04.png)

这个页面为最后的信息确认页面，如信息无误，按照图中提示操作，并点击红框内的Submit提交。

9. 完成以后，等待苹果公司的确认电话，电话中会核实相关信息，确认完成后，即可填写信用卡信息，缴费，完成申请。
10. 申请期间有任何疑问，可以拨打苹果开发者中心的电话400-670-1855咨询。

注：所有过程中，**只有**在接到苹果公司电话后缴纳开发者计划的**首年年费￥688.00**，其他步骤均不收费。

### 生成发布证书

1. 打开苹果开发者中心：[https://developer.apple.com](https://link.jianshu.com/?t=https%3A%2F%2Fdeveloper.apple.com)，点击：`Account`

![屏幕快照 2018-04-27 下午3.20.22](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8B%E5%8D%883.20.22.png)



下面输入已付款过的`Apple`账号和密码登录（如果你的电脑已经保存了密码，会直接进入）

![1195707-eba14215480b44fa](image/1195707-eba14215480b44fa.png)

2. 点击：`Certificates`,`Identifiers & Profiles` (专门生成证书，绑定`Bundle Id`，绑定`device`设备，生成描述文件的地方)
3. 点击`Certificates`生成证书：选择`iOS, tvOS, watchOS`—>选择`All`—>点击右上角新添加证书

 ![1195707-925259aa6b3fc5e6](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/1195707-925259aa6b3fc5e6.png)

4. 由于是做`App`上传，选择生产证书（选择`App Store and Ad Hoc`）

![1274138-1b6916e4fc4b352c](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/1274138-1b6916e4fc4b352c.png)

**注意：**一个开发者账号只能创建（1-2个开发（测试）证书，2-3个生产（发布）证书），如果你的`App Store Ad Hoc`前面的按钮不能选择，则代表你的这个账号无法再创建新的生产证书了

然后接上上图，生产证书部分继续

![1274138-880b2a6b2ef83dcf](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/1274138-880b2a6b2ef83dcf.png)



![屏幕快照 2018-04-27 下午3.36.36](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8B%E5%8D%883.36.36.png)

![屏幕快照 2018-04-27 下午3.37.52](image/屏幕快照 2018-04-27 下午3.37.52.png)

5. 上传`CSR`文件去获取证书（`CSR`文件需要我们到本机钥匙串里去创建）

(1) 在`Launchpad`的**其他**里面，点击**钥匙串访问**弹出如下界面

![屏幕快照 2018-04-27 下午3.39.06](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8B%E5%8D%883.39.06.png)

![屏幕快照 2018-04-27 下午3.39.48](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8B%E5%8D%883.39.48.png)

(2) 工具栏选择**钥匙串访问**->**证书助理**->**从证书颁发机构请求证书...**

![屏幕快照 2018-04-27 下午3.40.42](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8B%E5%8D%883.40.42.png)

![屏幕快照 2018-04-27 下午3.41.29](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8B%E5%8D%883.41.29.png)

(3)将`CSR`文件保存到`MAC`磁盘的某个位置（这里我选择的是桌面，进行存储）

![屏幕快照 2018-04-27 下午3.42.19](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2018-04-27+%E4%B8%8B%E5%8D%883.42.19.png)

![屏幕快照 2018-04-27 下午3.43.25](image/屏幕快照 2018-04-27 下午3.43.25.png)

![1274138-db714fde2cafeff9](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/1274138-db714fde2cafeff9.png)

(6) 然后回到浏览器，点击`Choose File...`

![屏幕快照 2018-04-27 下午3.44.48](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%883.44.48.png)

(7) 选择创建好的：`CertificateSigningRequest.certSigningRequest`文件，点击`选取`

![屏幕快照 2018-04-27 下午3.45.43](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%883.45.43.png)

点击`Generate`上传证书

![屏幕快照 2018-04-27 下午3.46.20](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%883.46.20.png)

(8) 跳转到如下界面，点击 **DownLoad** 下载生成的证书（`cer`后缀的文件），然后点击`Done`，你创建的发布证书就会存储在帐号中。

![屏幕快照 2018-04-27 下午3.47.25](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%883.47.25.png)



**注意：**这个证书只能下载一次。点击下载后，关闭页面后就不能再回到下载页面了。

6. 创建App IDs 绑定App的Bundle Identifier

(1)  点击App IDs,进入如下界面，点击右上角的 **+** 号

![屏幕快照 2018-04-27 下午3.51.35](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%883.51.35.png)

(2) 填写`App IDs`和`Bundle Identifier`

![屏幕快照 2018-04-27 下午3.52.42](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%883.52.42.png)

 **注意：**

(1) 上传`App`使用的`Bundle Identifier`(不要有`-`，都是英文`+`数字)必须是固定的，不能使用占位符。

(2) 如果你的`Bundle Identifier`已经在网站上绑定了，如果你又修改了你工程里面这个`Bundle Identifier`的话，需要重新进入到开发者账号里面绑定。

![屏幕快照 2018-04-27 下午3.55.16](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%883.55.16.png)

下面选择`App`中包含的服务，默认有两项，其余的根据自己项目的需求进行选择

![屏幕快照 2018-04-27 下午3.56.54](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%883.56.54.png)

(3) 点击`Continue`

![屏幕快照 2018-04-27 下午4.00.51](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.00.51.png)

(4) 点击`Register`

![屏幕快照 2018-04-27 下午4.01.57](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.01.57.png)

(5) 点击`Done`

![屏幕快照 2018-04-27 下午4.02.43](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.02.43.png)

7. 生成描述文件（将证书和Bundle Identifier关联起来）

   （1）找到`Provisioning Profiles` ，点击`All`，然后点击右上角`+`号

   ![屏幕快照 2018-04-27 下午4.05.50](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.05.50.png)

   （2）因为是发布，所以选择下面`App Store`这个描述文件，点击`Continue`

   ![屏幕快照 2018-04-27 下午4.06.29](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.06.29.png)

   （3）在App ID 这个选项栏里面找到你刚刚创建的：`App IDs`（`Bundle Identifier`） 类型的套装，点击`Continue`

   ![屏幕快照 2018-04-27 下午4.06.29](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.06.29.png)

   （4）选择你刚创建的发布证书（或者生成p12文件的那个发布证书），根据自己电脑上的发布证书日期来选择，点击Continue

   ![屏幕快照 2018-04-27 下午4.07.50](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.07.50.png)

   （5）在`Profile Name`栏里输入一个名字（这个是`Provisioning Profiles`文件的名字，可随便输入，在这里我用工程名字，便于分别），然后点击`Generate`

   ![屏幕快照 2018-04-27 下午4.08.37](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.08.37.png)

   （6）`Download`生成的PP文件，然后点击`Done`，双击安装（闪一下就完事了，没其它效果）

   ![屏幕快照 2018-04-27 下午4.09.33](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.09.33.png)

   ​

申请相应类型开发者账号后，就可以下载Xcode编译器，并且配置开发者证书进行项目打包或者直接用Xcode进行真机安装。

## 安装

### 使用Mac系统安装

项目下载后，双击如下打开项目

![屏幕快照 2018-04-27 下午4.14.02](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.14.02.png)

用Xcode工具直接把App安装进手机（command + R），这样的安装需要让所有需要安装的手机通过有线的方式连接到电脑进行安装。

![屏幕快照 2018-04-26 下午5.24.44](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-26%20%E4%B8%8B%E5%8D%885.24.44.png)

### 打包安装

打包安装也叫AD-Hoc安装。将源代码编译后打包成package。

![屏幕快照 2018-04-27 下午4.26.22](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.26.22.png)



![屏幕快照 2018-04-27 下午4.28.49](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.28.49.png)

![屏幕快照 2018-04-27 下午4.29.56](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.29.56.png)

![屏幕快照 2018-04-27 下午4.30.38](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.30.38.png)

 ![屏幕快照 2018-04-27 下午4.33.12](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.33.12.png)

![屏幕快照 2018-04-27 下午4.31.33](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%884.31.33.png)

这种方式相比于企业级证书安装，则是限制了安装的设备数量。

### 企业级发布安装

a. 与AD-Hoc打包的区别在于选择 `Save for Enterprise Deployment` 进行打包。

![屏幕快照 2018-04-27 下午5.00.29](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%885.00.29.png)

这里要勾选下图这一栏 `Include manifest for over-the-air installation.` ，勾选以后会生成一个 `manifest.plist` 的文件，之后发布会用到。不针对某一机型就全选吧

![屏幕快照 2018-04-27 下午5.03.27](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%885.03.27.png)

打包完成后得到两个文件 `ipa（选中一个通用的就好，其他不用管它）` 和 `plist` 。

![屏幕快照 2018-04-27 下午5.05.58](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%885.05.58.png)

制作App安装图标，这里需要两个不同尺寸的图标文件，尺寸分别是 `57 * 57` 和 `512 * 512` ，这个是在安装时显示安装进度时的图标，安装完成后显示的还是 `App` 本身的图标。

然后将 `ipa 安装包` 以及 `图标` 文件上传至自己的服务器

b. 修改 manifest.plist 文件

下面三处分别填写对应服务器上文件地址（我这里借用前辈的截图，换你自己服务器的地址就好），且服务器必须支持 `HTTPS` 协议

![屏幕快照 2018-04-27 下午5.10.36](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%885.10.36.png)

c.将 plist 文件上传至服务器

`plist` 文件可以不用和 `ipa 安装包` 以及 `图标` 文件放在一起，只要 `plist` 文件中的地址指向是正确的就行，并且存放 `plist` 的服务器必须支持 `HTTPS` 协议

 ![屏幕快照 2018-04-27 下午5.12.44](https://s3-ap-southeast-1.amazonaws.com/s3.box.images01/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202018-04-27%20%E4%B8%8B%E5%8D%885.12.44.png)

d.手机安装 App

服务器网址可生成安装二维码，下载安装后，如果想打开 `App` 还需要在手机 `设置` - `通用` - `描述文件与设备管理 （不同系统可能名字不一样）` 里面选择相应的 `证书` ，点击 `信任` 后即可打开 `App`