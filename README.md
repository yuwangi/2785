# 仓储物流 PDA 扫码演示系统

## 🛠 技术栈
- Frontend: Vue3 + Vite + Uniapp
- Environment: Docker + Nginx

## 🚀 启动指南 (How to Run)
1. 确保 Docker Desktop 已启动。
2. 在根目录执行：`docker compose up --build`
3. 等待容器启动完成。

## 🔗 服务地址 (Services)
- Frontend: http://localhost:32785

## 🧪 验证指南 (Verification)
1. **访问界面**：打开 http://localhost:32785，可以看到现代化风格的识别表单，所有文案均为中文。
2. **验证扫码 (PDAScanner)**：使用外接扫码枪扫描任意条码，系统将通过 Toast 进行自定义提示。
3. **表单校验测试**：在未获取条码的情况下点击“确认录入”，触发 UI 层的 Toast 错误提示（非原生 alert）。
4. **正常提交流程**：扫码后点击提交，按钮会进入 loading 状态，完成后展示操作成功的美观提示。

## 📱 PDA 设备使用说明
若要在真实的 PDA（掌上扫码设备）中使用当前项目，请按照以下步骤操作：

1. **连接同一局域网**：确保您的 PDA 设备与运行该 Docker 容器的主机（电脑）连接在同一个 WiFi 或局域网下。
2. **获取主机 IP 地址**：在电脑的终端/命令行中，输入 `ipconfig` (Windows) 或 `ifconfig` (Mac/Linux) 以获取本机的 IPv4 地址（假设为 `192.168.1.100`）。
3. **PDA 扫码配置**：通常 PDA 系统自带“扫码输出方式”设置项，请确保其设置为 **“键盘输出 (Keyboard Emulation)”**，并且后缀（结束符）包含 **“回车 (Enter)”**。
4. **在 PDA 上访问**：打开 PDA 上的内置浏览器或微信/企业微信，输入地址 `http://<您的主机IP>:32785` （例如 `http://192.168.1.100:32785`）。
5. **开始扫码**：点击页面中的“产品条码”输入框获取焦点，然后按下 PDA 的物理扫描按键扫描条码即可自动触发页面的扫码识别和 UI 提示。
