Welcome to the ssocket-oc wiki!
## 创建项目
1. 安装 mac Xcode
2. 安装 mac cocoapods
3. 执行 `pod lib create project_name` 后依次输入
```shell
What platform do you want to use?? [ iOS / macOS ]
  > ios
what language do you want to use?? [ Swift / ObjC ]
  > objc
Would you lick to include a demo application with your library? [ Yes / No ]
  > yes
Which testing frameworks will you use? [ Specta / Kiwi / None ]
  > none
would you like to do view based testing? [ Yes / No ]
  > no
What is your class prefix? 
  > project_name
```
## 书写项目
1. 在 Github 上新建空想项目并 clone 到本地
2. 将新建的 cocoapods xcode 项目拷贝到 Github 项目目录下
3. 在 `./${project_name}/Classes/` 目录下编写代码
4. 在 `${project_name}/${project_name}.podspec` 文件里 `s.dependency '${model_name}'` 为外部引用相当于其他项目的 `pod '${model_name}'`

## 上传项目到 trunk 提供 `pod '${project_name}'` 第三方引用支持
1. 注册 trunk 账号，如果有就不用了，执行 `pod trunk register ${你的邮箱地址} ${用户名} -verbose`
2. 检查账号可用性 `pod trunk me`
3. 配置 Github 账号邮箱, 
```shell
git config --global user.name "${username}"
git config --global user.email #{email_address}

# ${project_name}/${project_name}.podspec 里的 s.author 与此一致
# trunk 账号 与此一致
```
3. 将代码上传到 Github 仓库中
4. 创建 tag，版本号与 `${project_name}/${project_name}.podspec` 里的 s.version 与此一致
5. 在项目根目录下执行 `pod spec lint ${project_name}.podspec --allow-warnings` 检查配置
6. 在项目根目录下执行 `pod trunk push ${project_name}.podspec --allow-warnings` 上传项目到 trunk [仓库](https://cocoapods.org)
7. 等待一天后即可在其他项目中使用 `pod '${model_name}'` 引入该库


