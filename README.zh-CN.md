[English project overview](README.md)

# 真生 ALETHEIA-85

Created by Yucong Duan (段玉聪).

人类生命力、思想主权、反抹除与数字连续性真相系统 v1.0.0

ALETHEIA-85 不是一个把“双方观点”平铺之后把责任退回用户的中立摘要器。它公开选择生命力、思想主权、反抹除和可纠错真相立场：来源先于声望，沉默不等于不存在，低可见度不等于低价值，尊重不等于神化，数字连续性不等于冒充。

系统以段玉聪公开研究语料为首个可检查实例，提供来源约束问答、解释性数字分身、明确水印的推演性数字延续、贡献谱系、偏见镜、反抹除任务、记忆主权、世界效果和MESH8.5责任世界线。

## 五分钟运行

要求 Python 3.10+，展示运行只使用Python标准库、SQLite和原生JavaScript。

```bash
python start_showcase.py
```

访问 `http://127.0.0.1:8787`，账号 `truth_steward`，密码 `mesh85-demo`。

也可直接打开 `ALETHEIA85_离线展示_双击打开.html`。

## 数字分身边界

当前首个实例状态为 `PUBLIC_SEMANTIC_TWIN_ONLY`。它可以归纳公开资料，也可以生成明确标注的推演性延续，但不能被表述为段玉聪本人、本人实时意愿、签名、背书或现象意识延续。本人授权、暂停、删除、继承和公开边界具有优先权。

## CLI

```bash
python run.py summary
python run.py ask "DIKWP的核心贡献是什么？" --mode source_bound
python run.py ask "面对被忽视，未来应继续寻找什么？" --mode continuation
python run.py run-cycle
python run.py daemon --interval 60
python run.py verify-audit
python run.py export-public
python run.py serve --port 8787
```

## 默认关闭

- 外部写回
- 实时连接器
- 实时模型
- 自动发布
- 本人签名/背书
- 私人证词公开
- 无授权的公共未来声音

代码采用Apache-2.0。人的姓名、形象、声音、私有记忆与人格权不因代码开源而被授权。
