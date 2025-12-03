<%*
// 1. 定义日期格式和文件夹路径
let date = tp.date.now("YYYY-MM-DD");
let title = date; // 用日期作为标题
let folderPath = "diary"; // 你想保存的文件夹名

// 2. 自动将文件命名为当前日期
await tp.file.rename(title);

// 3. 自动将文件移动到指定文件夹
await tp.file.move(folderPath + "/" + title);
-%>
<% tp.date.now("YYYY-MM-DD") %> | <% await tp.system.prompt("关键词总结（用空格或英文逗号分隔）") %>

## 今天完成了：
- 
## 明天打算做：
- 

---
**昨日回顾**： [[<% tp.date.yesterday("YYYY-MM-DD") %>]]
**明日计划**： [[<% tp.date.tomorrow("YYYY-MM-DD") %>]]