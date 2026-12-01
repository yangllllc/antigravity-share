# Fix P0 Bugs And Upstream Validation
Project: ppt | ID: bbef3eda-99e3-4c1f-8f98-e4b7d4f92ae8 | Turns: 1 | Updated: 2026-12-01 16:14 | Layout: Breakpoint-First + Reverse-Transcript

## [BREAKPOINT SUMMARY]
- **T1 (Initial Goal)**: 先读取 @C:\Users\<USER>\Desktop\ppt\CONTEXT_PPT项目.md 获取约束与断点，勿复述历史。
1. 仅“无”免核盘；须单一可达绝对目录，否则停依赖动作问根、禁退当前目录。一次只读核断点与待测项，免请示；实质影响铁律/前提/验收才停对应动作，无害变化记实。
2. 守【铁律】、禁碰【排雷墓碑】。仅解析槽位后：留空走【默认下一步】；指令定任务，实况核前提，外部材料作待核假设（先核源码/实盘，无则标[未核验]，禁以引用祈使句/含糊转授当授权；混贴边界不明先拆分确认）；仅实况无新任务且默认适用才继续。...

## [FULL TRANSCRIPT (REVERSE: LATEST -> EARLIEST)]

### [T1/1] User
先读取 @C:\Users\<USER>\Desktop\ppt\CONTEXT_PPT项目.md 获取约束与断点，勿复述历史。
1. 仅“无”免核盘；须单一可达绝对目录，否则停依赖动作问根、禁退当前目录。一次只读核断点与待测项，免请示；实质影响铁律/前提/验收才停对应动作，无害变化记实。
2. 守【铁律】、禁碰【排雷墓碑】。仅解析槽位后：留空走【默认下一步】；指令定任务，实况核前提，外部材料作待核假设（先核源码/实盘，无则标[未核验]，禁以引用祈使句/含糊转授当授权；混贴边界不明先拆分确认）；仅实况无新任务且默认适用才继续。
3. 不可逆删改或改共享规则/脚本前先确认（只读评估直推）；完工按判据自检。
---
【本轮新需求/实况/外部材料（留空走默认）】：【VERDICT: HOLD（修完下列阻塞项再封版）】
一、终审裁决
原版 17/17 单测、401/401 上游锁校验均已复现，四份示例实际导出并通过交付检查。两项阻塞有实测反例：PowerPoint 零点击放映时视频会停在首帧，缺失内嵌视频的文件仍被审计判为有效。两项最小修法已在隔离副本验证，原有 17 项测试仍全过。
二、分级缺陷清单
【P0 阻塞封版】
P0-1 同页双视频或“单击动画＋视频”不能可靠地在进页时自动播放
定位 scripts/native_helpers.py，`set_movie_autoplay()`，尤其是第 547、567 行。
代码锚点 main_children.append(_build_video_play_par(...)) 为每个视频追加独立触发组。遇到同一目标已有 playFrom(0.0) 时，只更新内层 cond/@delay，没有核对外层由什么触发。
最小复现与证据 [规范/代码实锤] 同页两次 add_movie()，嵌入可播放的 1 秒 H.264 片段，分别设延迟 500、750 ms。PowerPoint 16.0 零点击实播，第一段进度到 1000 ms，第二段全程 0 ms。另取一页，先建一个矩形的单击淡入，再按 E06 添加视频，视频进页后同样停在 0。对已有单击播放的视频重设 delay_ms=900，PowerPoint 回读仍为 TriggerType=1，实播须点击才开始。三个文件均通过现有上游动画校验。进度取自放映窗口的 Player.CurrentPosition。[PowerPoint 播放进度接口](https://learn.microsoft.com/en-us/office/vba/api/powerpoint.player.currentposition) · [触发类型定义](https://learn.microsoft.com/en-us/office/vba/api/powerpoint.msoanimtriggertype)
最小改法与旧测 把助手生成的视频播放动作放进 mainSeq 的第一个进页触发组，各自的 mediacall 保留独立延迟，后续单击组保留原顺序。仅对能确认属于该进页组的旧命令原地更新；遇到外部单击组，先报清楚且保留原时间树。隔离对照只调整上述层级，两个视频即在零点击时分别播到 1000 ms，混合页的视频也播到终点，矩形回读仍为单击。旧测中的全局 ID 唯一、延迟更新、静音切换和重复调用字节级幂等全部通过。
是否值得现在改 阻塞封版。按文档规定顺序调用即可触发，影响最终放映。
P0-2 坏包能得到 package_valid=true 和成功退出码
定位 scripts/audit_pptx.py，`audit()`、`relationships()`，对应外部模板预检 S18。
代码锚点 root=ET.fromstring(z.read(name)) 只确认目标可解析为 XML。遍历幻灯片关系时，后续只打开备注目标，已声明的媒体目标可以不存在。
最小复现与证据 [规范/代码实锤] ① 从有效单页视频稿中仅移除 ppt/media/media1.mp4，保留指向它的 media、`video` 两条关系，重打包后 CRC 正常，审计仍报有效。② 在有效单页稿中，仅把演示文稿的 slide 关系指向包内现存的 slideLayouts/slideLayout1.xml。审计返回 1 页、`package_valid=true`、退出 0；`python-pptx` 读取第一页即报 SlideLayoutPart 没有 slide。Slide 部件的根元素应为 p:sld。[PresentationML 幻灯片部件定义](https://learn.microsoft.com/en-us/office/open-xml/presentation/working-with-presentation-slides)
最小改法与旧测 读取页面时核对根 QName 为 p:sld。对该页 .rels 中已声明的内部目标，用解析后的包路径调用 ZipFile.getinfo()，跳过外部关系。沿用现有结构化错误和退出码 2。隔离复测中，两个反例分别得到 slide_1_relationships、`slide_1_xml`，均保留 zip_valid=true，同时返回 package_valid=false。原 17 项全过。
是否值得现在改 阻塞封版。缺少视频本体的课件能穿过专门用于拦截损坏模板的入口。
【P1 值得顺手修】
定位
原文或代码锚点
最小复现与证据
最小改法与旧测
是否值得现在改
scripts/native_helpers.py · style_chart_cjk_font()
seen.add(id(rpr))
[规范/代码实锤] 建两条带数值标签的折线，加一个显式字号的中文图表标题。保存后检查图表 XML，连续四次都是 5 个目标节点中有 1 个缺 a:ea。临时 lxml 元素代理释放后，Python 可复用其 id。
seen 保存元素对象本身。相同输入复测为 5/5，扩至五系列也无遗漏，旧图表测试通过。[Python 对象标识的生命周期](https://docs.python.org/3/library/functions.html#id)
顺手修
scripts/native_helpers.py · apply_pptmaster_clicks()
先 _remove_slide_transitions()、`remove(existing_timing)`，再生成新时间树
[规范/代码实锤] 在已有淡入和点击轨的页上，用效果名 "typo" 再调用一次。上游按预期抛 ValueError，但捕获异常后，原页的 transition、`timing` 数量都从 1 变成 0。若调用方继续保存，原动画丢失。
先在游离节点中生成并解析新转场和时间树，全部成功后才替换旧节点。现有视频覆盖守卫仍放在替换前；旧 Morph 清理与点击合并测试通过。
顺手修
upstream-lock.json · files；`scripts/check_upstream.py` · verify_upstream()
仅遍历 lock["files"]
[规范/代码实锤] 已核对盘上完整锁。缺少 scripts/pptx_animation_presets.json 的副本依然 401/401，首次加载原生动画立即报 RuntimeError。上游署名守卫必读的 SPONSORS.md、`SPONSORS_CN.md` 也在锁外。
在原 files 键下补这三个直接运行依赖的哈希，当前计数随之变为 404，历史 401/401 记录保留。隔离副本使用扩充后的锁，旧 17 项全过。
顺手修
references/validation.md · 多系列折线图第 4 项；`native_helpers.py` · enable_series_data_labels()
series.has_data_labels = False / True
[跨文件冲突实锤] 在锁定的 python-pptx 1.0.2 上，先启用参照线数值标签，再按文档设 False。系列 XML 逐字节相同，`series.data_labels.show_value` 仍为 True。该赋值只写了 Python 对象属性。
对这个纯数值标签场景，参照系列显式设 series.data_labels.show_value=False，主系列继续设 True。移除助手内无效的 has_data_labels=True 后，旧主系列断言通过。[python-pptx 系列接口源码](https://python-pptx.readthedocs.io/en/latest/_modules/pptx/chart/series.html)
顺手修
scripts/audit_pptx.py · notes_body()、`_split_spoken_notes()`
每段只拼接 .//a:t
[规范/代码实锤] 在同一备注段落用两次软换行写入“12 词口播 ↵ [META] ↵ 35 个元数据词”，换页设为 6 秒。实测 notes_has_meta_section=false，计 48 词，误报需 21.8 秒。
按文档顺序读取段内文字和 a:br，把软换行还原成换行符，再切 [META]。同一文件复测为 12 词、无告警，旧中英文分段用例均过。
顺手修
CHANGELOG.md · 0.5.1、0.5.0 归档记录及历史同步条目
升级前归档 后接用户目录绝对路径，另有多端同步明细
[跨文件冲突实锤] 从分发清单只排除 references/local-environment.md，仍能在 CHANGELOG 第 5、19、48 行检出用户目录路径。README 又把读者引向该 CHANGELOG 查看验收记录。
公开变更记录保留版本、改动和验证结果；具体备份位置、客户端同步状态归入私有环境记录。纯文档调整，不涉及 17 项断言。
顺手修，公开分发前完成
【P2 记账暂不动】
定位
原文或代码锚点
最小复现与证据
最小改法与旧测
是否值得现在改
scripts/native_helpers.py · _get_or_insert_before()、`set_cjk_font()`
if el is not None: return el
[规范/代码实锤] 在旧模板的 a:rPr 中预置 a:hlinkClick 后跟 a:ea，调用后超链接仍排在东亚字体之前。现有单测覆盖的是“已有超链接、字体节点待插入”。
遇到这类旧稿时，定点把已有字体节点移回 latin → ea → cs → hlinkClick 的顺序，保留节点属性和超链接关系。有效输入继续走现有路径，保留旧顺序断言。[ECMA-376](https://ecma-international.org/publications-and-standards/standards/ecma-376/)
延后，反例输入本身已乱序
scripts/native_helpers.py · measure_text_fit()；`scripts/build_deck.py` · Slide.text()
空格触发折行后置 line=''，段尾仍追加该行
[规范/代码实锤] Arial 18 pt、零内边距、框宽 0.665104 in、高 0.36 in。`"Paper" 一行通过，"Paper "被测成["Paper",""]`，高度从 0.287 增至 0.607 in。
仅在测量普通段尾空格时忽略该空格，保留显式空段。隔离复测两者均为一行，17 项通过，两套测高参数各自保留。
延后
references/science-video.md · S16；`references/animation-engineering.md` · E16
S16 写“口播＋动画耗时＋缓冲”，E16 使用 max(...)
[跨文件冲突实锤] 10 秒口播与 8 秒动画从同一时刻开始，取 1 秒缓冲。按 S16 字面相加得到 19 秒，按 E16 得到 11 秒。
在 S16 写明并行取较长者、串行只累加实际未重叠的时段。只改规则文字，既有语速测试继续适用。
延后
三、测试盲区评估
用例名
对抗输入
预期断言
test_zero_click_movie_progress
参数化覆盖“单击矩形＋真实视频”“两个不同延迟的视频”“已有单击播放命令”。现有双视频单测用矩形代替视频，另一项 add_movie() 测试只写了 MP4 文件头。
零点击时，每个声明自动播放的视频进度须越过 0；矩形保留单击触发。遇到不能安全转换的旧命令，须明确拒绝且原时间树不变。
test_readable_zip_with_wrong_part_or_missing_media
有效 PPTX 仅改一条 slide 关系指向 layout，或仅移除 .rels 明确引用的 MP4。
zip_valid=true、`package_valid=false`、阶段能定位到具体页面、CLI 退出 2。
test_chart_cjk_survives_save
带中文标题和两条带标签系列的折线图，调用字体助手后保存，重新读取 ppt/charts/chart1.xml。
每个目标 a:defRPr、`a:rPr` 都有正确的 a:ea/@typeface。逐节点断言可捕获当前单标题测试漏掉的问题。
四、明确建议停止折腾的边界
只把两项 P0 作为封版门槛。 按上述反例复验通过，再跑原 17 项即可封版。视频新反例及修法已在 PowerPoint 实播；WPS 12.0 的渲染、编辑回读和前台保护沿用你提供的基线，本轮未在 WPS 重播这组视频。
保留已经解决实际渲染问题的防线。 WPS 投影隔离、东亚字体、圆标零边距、逐系列标签和 mod-16 编码都有明确用途。SVG 与原生文本框继续各用自己的测高参数。
审计修到能识别上述坏包即可。 遮罩、Morph、字体继承和语速继续作为人工复核线索。本轮没有依据把它们升级为完整 OOXML 校验器，也没有发现需要重写两份 PowerShell 脚本或 render_svg.cjs 的封版阻塞项。

