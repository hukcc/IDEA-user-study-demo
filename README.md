# 图像质量评估 - User Study Demo

一个用于图像生成质量对比的用户研究工具。

## 功能特点

- 🎯 盲测设计：自动随机打乱选项顺序
- 📱 响应式：支持手机和电脑访问
- 🔍 图片放大：点击查看细节
- ⌨️ 快捷键：A/B 选择，Enter 确认
- 📊 统计结果：完成后显示胜率
- 💾 导出数据：JSON 格式结果
- ☁️ 云端收集：自动提交到 Google Sheets

## 快速开始

1. 直接用浏览器打开 `index.html`
2. 或部署到任意静态服务器

## 自定义数据

编辑 `index.html` 中的 `samples` 数组：

```javascript
const samples = [
    {
        id: 1,
        gt: 'images/sample1_gt.png',      // Ground Truth
        ours: 'images/sample1_ours.png',  // 你的方法
        other: 'images/sample1_other.png' // 对比方法
    },
    // 添加更多样本...
];
```

---

## ☁️ 配置 Google Sheets 自动收集数据

按照以下步骤，让所有参与者的结果自动收集到你的 Google 表格中：

### 第一步：创建 Google 表格

1. 打开 [Google Sheets](https://sheets.google.com)
2. 创建一个新的空白表格
3. 在第一行添加表头（可选，脚本会自动添加）：
   - A1: `时间戳`
   - B1: `用户ID`
   - C1: `总样本数`
   - D1: `Ours胜出`
   - E1: `Baseline胜出`
   - F1: `胜率`
   - G1: `详细数据`
   - H1: `设备信息`

### 第二步：创建 Google Apps Script

1. 在 Google 表格中，点击菜单：**扩展程序** → **Apps Script**
2. 删除编辑器中的所有默认代码
3. 复制粘贴以下代码：

```javascript
function doPost(e) {
  try {
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    const data = JSON.parse(e.postData.contents);
    
    // 如果是第一行，添加表头
    if (sheet.getLastRow() === 0) {
      sheet.appendRow([
        '时间戳', '用户ID', '总样本数', 'Ours胜出', 'Baseline胜出', 'Ours胜率', '详细数据', '设备信息'
      ]);
    }
    
    // 验证数据完整性
    if (!data.oursWins || !data.otherWins || !data.totalSamples) {
      throw new Error('Missing required data: oursWins, otherWins, or totalSamples');
    }
    
    // 计算 Ours 的胜率（Ours胜出数 / 总样本数）
    const winRate = data.totalSamples > 0 
      ? (data.oursWins / data.totalSamples * 100).toFixed(1) + '%'
      : '0.0%';
    
    // 验证数据一致性
    const totalWins = data.oursWins + data.otherWins;
    if (totalWins !== data.totalSamples) {
      // 如果总数不匹配，记录警告但继续处理
      console.warn('Warning: Total wins (' + totalWins + ') does not match total samples (' + data.totalSamples + ')');
    }
    
    // 添加数据行
    sheet.appendRow([
      data.timestamp,
      data.userId,
      data.totalSamples,
      data.oursWins,
      data.otherWins,
      winRate,
      data.details,
      data.userAgent
    ]);
    
    return ContentService.createTextOutput(JSON.stringify({success: true}))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (error) {
    return ContentService.createTextOutput(JSON.stringify({success: false, error: error.toString()}))
      .setMimeType(ContentService.MimeType.JSON);
  }
}

function doGet(e) {
  return ContentService.createTextOutput('User Study Data Collection Service is running!');
}
```

4. 点击 **保存** 按钮（或 Ctrl+S）
5. 给项目命名，例如 "User Study Collector"

### 第三步：部署为 Web 应用

1. 点击右上角的 **部署** → **新建部署**
2. 点击 ⚙️ 图标，选择 **Web 应用**
3. 填写配置：
   - **说明**：User Study Data Collector
   - **执行身份**：选择 **我（你的邮箱）**
   - **谁有权访问**：选择 **任何人**
4. 点击 **部署**
5. 授权访问（首次需要授权）
6. **复制生成的 Web 应用 URL**（形如 `https://script.google.com/macros/s/xxx/exec`）

### 第四步：配置你的 Demo

1. 打开 `index.html`
2. 找到这一行（约第 660 行）：
   ```javascript
   const GOOGLE_SCRIPT_URL = '';
   ```
3. 将你复制的 URL 粘贴进去：
   ```javascript
   const GOOGLE_SCRIPT_URL = 'https://script.google.com/macros/s/你的ID/exec';
   ```

### 完成！

现在每个参与者完成评估后，数据会自动发送到你的 Google 表格！

---

## 部署方式

### Vercel（推荐）
```bash
npm i -g vercel
vercel
```

### GitHub Pages
1. 上传到 GitHub 仓库
2. Settings → Pages → 启用

### Netlify（最简单）
直接拖拽文件夹到 https://app.netlify.com/drop

---

## 常见问题

**Q: 数据没有提交成功怎么办？**
A: 检查 GOOGLE_SCRIPT_URL 是否正确配置，确保 Google Apps Script 已正确部署。

**Q: 可以离线使用吗？**
A: 可以，但需要图片文件是本地的。离线时数据只能手动导出。

**Q: 如何分析结果？**
A: Google Sheets 中的数据可以直接使用筛选、图表等功能分析，也可以导出为 CSV/Excel。
