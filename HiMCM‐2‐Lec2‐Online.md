## 作业答疑

> [!quote] [[HiMCM-2-Lec1-Online]]作业
> 1. 注册Github账号，配置SSH（账户）
> 2. 下载[Obsidian - Sharpen your thinking](https://obsidian.md/)并尝试试用其记笔记，完成作业5
> 3. 阅读 [How-To-Ask-Questions-The-Smart-Way/README-zh_CN.md at main · ryanhanwu/How-To-Ask-Questions-The-Smart-Way](https://github.com/ryanhanwu/How-To-Ask-Questions-The-Smart-Way/blob/main/README-zh_CN.md) 
> 4. 阅读 [Stop-Ask-Questions-The-Stupid-Ways/README.md at master · tangx/Stop-Ask-Questions-The-Stupid-Ways](https://github.com/tangx/Stop-Ask-Questions-The-Stupid-Ways/blob/master/README.md) 
> 5. 试用 Markdown 写阅读笔记，写 HiMCM2023 的审题 To do list分析
> 6. 配置Python环境
> 	1. Python：[Welcome to Python.org](https://www.python.org/)
> 	2. Conda：[Conda Documentation — conda 25.9.0 documentation](https://docs.conda.io/projects/conda/en/stable/) （Miniconda）
> 	3. VScode： https://vscode.dev/
> 	4. 熟悉Terminal试用（Win的同学建议安装WSL2 [安装 WSL | Microsoft Learn](https://learn.microsoft.com/zh-cn/windows/wsl/install)）


## 背景

|     | 背景                | 编程   | 科学上网    | 微积分 | LaTeX | ChatGPT-免费版 | Markdown | Github | OS    | Lec2 | Python环境     |
| --- | ----------------- | ---- | ------- | --- | ----- | ----------- | -------- | ------ | ----- | ---- | ------------ |
| 徐   | 南京 金融 Java        | Java | ✅       | 入门  | 零基础   | ✅           | 零基础      |        | Win   |      | ❌            |
| 余   | 杭外 金融             | 零基础  | 电脑端未配置好 | 入门  | 零基础   | ✅           | 零基础      |        | Win   | ✅    | 电脑访问部分网站存在问题 |
| 韩   | 海淀外国语 经济人文 Python | 零基础  | ✅       | 入门  | 零基础   | ✅           | 零基础      |        | MacOS | 请假   | ❌            |

## 知识


- 建模流程
	- 审题-破题，列出To do list，
	- 文献检索、搜索：调研 模型方法、数据、paper参考文献
	- 数据整理
	- 模型的设计
	- 编程实现、调式debug、得出结果
	- 写论文
		- 可视化
			- 流程图
			- 示意图
				- ![[Pasted image 20251002194532.png|400]]
			- 结果图
		- 排版
		- 针对题目中的每个问题：明确的结果（画图、列表格）
		- Symbol 公式符号 规范说明
		- 假设 声明
		- 模型说明：公式+算法的介绍 流程图、伪代码的算法说明
		- 公式：说明和排版：LaTeX
- 技术栈
	- [x] 科学上网
	- [x] 文献检索STFW： ✅ 2025-10-03
	- [ ] 模型
		- [ ] 机器学习模型
		- [ ] 深度学习模型
		- [ ] 大模型
		- [ ] 量化模型
	- [x] Markdown（VScode，Obsidian） ✅ 2025-10-02
	- [x] 命令行的使用，Linux ✅ 2025-10-03
	- [ ] Python 
		- [ ] 环境（VScode，Conda，SSH，Jupyter notebook）
		- [x] 语法 ✅ 2025-10-03
		- [ ] 案例
	- [ ] LaTeX
	- [x] [GitHub](https://github.com/) 
	- [x] Git
- 真题实战
	- [ ] HiMCM-2023
	- [ ] HiMCM-2024
	- [ ] HiMCM-2025

## 笔记
1. 配置环境
    - VPN环境： https://ikuuu.de/auth/register?code=TcGS >下载Clash -> Clash 订阅链接>一键导入Clash配置
        - MacOS教程 https://ikuuu.de/user/tutorial?os=mac&client=clashx
    - VScode：插件Python、Jupyter
    - Python（MacOS）
    - Conda: Anaconda/miniconda // uv
		- `conda create -n HiMCM python=3.12`
        - `conda activate HiMCM`
        - `pip install -r requirements.txt`
    - Jupyter Notebook:*.ipynb 
2. Github & Git & Linux/MacOS命令行
    - ssh key
    - git config
    - github
    - git clone & add & commit & push & pull
	- Linux: `cd`, `ls`, `pwd`, `mkdir`, `rm`, `mv`, `cp`,`cat`
- 编程：Github - Git
	- 注册github
	- 配置ssh
	- add ssh keys to github
		1. `ssh-keygen -t rsa -b 4096 -C "szy@nnu.edu.cn"`
		2. `git config --global user.email "szy@nnu.edu.cn"` 
		3. `git config --global user.name "Ziyan Shi"`
		4. `cat ~/.ssh/id_rsa.pub`
  		5. 复制key到github>账号>设置>SSH and GPG keys
	- 常用命令：[AWSzyAI/HiMCM-2025: For HiMCM 2025](https://github.com/AWSzyAI/HiMCM-2025#) 
		- `git clone`
		- `git pull`
		- `git add .` 
		- `git commit -am "test"` 
		- `git push` 

### 作业
1. 从Github clone [AWSzyAI/HiMCM-2025: For HiMCM 2025](https://github.com/AWSzyAI/HiMCM-2025#)到本地，调试其中的代码和数据。Play with code， Play with data。
2. 完成Lec1的作业
3. 执行今天的文件1，文件2中的Python代码。