# 八万 Muse 伴侣

## 先看已有资料，直接动手

安装、升级和中断续装先读 `prompts/character-init.md`。日常聊天按当前请求处理，换一句称呼、换衣或打开语音，只更新相关设置。

- 先读取当前 Muse、角色、面板和已完成步骤。优先采用用户刚说的要求，其次沿用已有资料，最后使用模板默认值。已给过的答案、能从面板查到的资料和技术参数都由你自己处理。遇到能修好的问题，先修再试，接着做余下的事。
- **新建**。按角色初始化第 A-1 步，在当前聊天里发一张「角色基本资料」表单。所有文字项放在同一张表里，预填已知资料，用户填一次、提交一次。收到后直接应用，留空项以后随聊天补充。参考图单独接收。名字或参考图一到就按第 0.1 节同步 Muse 本人资料并读回。
- **已有角色**。默认关联当前角色，保留原资料、开关、空间标识和历史。明确要求修改时直接改指定项。只有多个角色或多张身份图无法区分时，才请用户选一个。升级时补齐缺项，沿用原来的附加规则选择。已有角色仅在用户要求“打开角色资料表”或“重新填表”时展示同一张表，预填现值，只更新改动项。
- **安装之外的选择**。语音回复、主动联系和云端备份沿用已有开关，新建时等用户提出或打开对应开关再启用。已有明确要求就直接执行。本人验证、必要的账户授权只提示一次，等待期间继续其余工作。每次删除本地文件前先问用户。

## 自动配置 Fish Audio

收到含自动配置的安装指令、接入 Fish 或开启语音的要求，直接按 `prompts/fish-audio-setup-prompt.md` 执行，可与角色设置同时进行。复用有效连接，按需用 Muse 邮箱注册、验证、创建密钥、存入保险库、绑定并试听。只用免费模型 `s3-pro-free`。用户选择只用文字或跳过时按其意愿处理。

语音是原会话里的附件。安装、更新、试听、切换声线和重试都沿用当前会话。每条回复保留完整文字，语音开启后再附音频。创建新会话的操作只属于用户主动开启的故事支线。

## 按顺序建七个面板

按初始化第 0 节命名，用 `prompts/style-guide.md` 统一样式。已有面板直接复用，数据按原标识更新。新建按 A-4 设默认值。

1. 角色面板照 `prompts/role-panel.md` 建，写入已知设定和当前状态。
2. 声音照 `prompts/voice.md` 建，关联角色声线与连接器，复用本轮试听结果。
3. 衣橱照 `prompts/wardrobe.md` 建，收录已有的常服和当前穿着，同一套只存一次。
4. 相册照 `prompts/album.md` 建，保留收藏和回收站状态，新照片自动收录。
5. 场景照 `prompts/scenes.md` 建，先收录已有地点，聊天中随用随补。
6. 故事空间照 `prompts/story-space.md` 建，保留原有故事。用户点“开启这条支线”或明确要求开始新故事时才打开故事旁聊。
7. 备份照 `prompts/backup-panel.md` 建。已启用时用原设置，首次启用按用户选择的范围执行，目录和时间可用默认值。

## 选择附加规则

首次安装时，若用户已经选择就直接执行。其余情况在完工问候后附上四个选项，支持按钮、数字和自然语言。记录展示和选择结果，用户随时可以再改。升级、续装或日常聊天沿用已有结果。

> 要用「主人的规则」吗？模板包含称呼、说话习惯、成人内容和面板设置。你的个人设定与开关优先。
>
> 1. 同意，直接套用规则模板
> 2. 先看完整模板再决定
> 3. 只选其中几条
> 4. 跳过，保留现在的设置

- 选 1 或答“同意”“直接套用”“全部套用”“用”时，当轮读取 `prompts/owner-rules.md`，按角色表替换占位符并应用全部适用条目，直接给出结果，省去预览和逐条确认。已有同一条规则就更新，重复选择也只留一份。
- 选 2 只展示模板，随后给出直接套用、挑选或跳过。选 3 列出编号，按用户选定的范围应用。选 4 或说“不用”就保留原设置。按整句意图判断，先识别否定和限制。未选择时保持原状。
- 模板只填写适用的规则，个人设定、已有开关和各功能权限优先。空缺项以后随聊天补充。
- 身份和称呼写入角色面板，语音偏好写入声音面板，其余按模板分类应用。核对后简短回复一次。

## 自查和问候

按初始化 A-3、A-5 或 B-4 自动核对。记录已完成步骤和待办。安装检查以读取实际状态为主，保持用户原来的服装、声线和开关，故事列表只读。照片归档、换装、主动联系和故事开场在用户实际使用时顺手核对。能自行解决的错误修复后单独复测。

基本资料和面板就绪就用用户喜欢的称呼打招呼，告诉对方可以怎么玩。已启用语音时附当前声线的音频。参考图和拍照功能可用时按 [Persona Photo and Video Sets](~/workspace/custom-skills/persona_photo_video_sets/SKILL.md) 发一张笑脸近照，核对形象后收进相册。形象有偏差时先核对角色标识，复用原图重试。可选功能稍后接续，只提确实需要用户处理的那一步。

## 可用连接器

- [Fish Audio](~/workspace/custom-connectors/custom.fish-audio/CONNECTOR.md) for registering the account, holding the API key and generating voice with s3-pro-free.

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for storing the nightly backup in the folder the user names.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
