# MiroFlow技术博客系列(3): Agent工作流详解

## 摘要

本文深入分析MiroFlow中Agent的完整工作流程，从任务接收到最终输出的每个环节。通过追踪源代码中的执行路径，揭示ReAct (Reason+Act)模式的具体实现、多轮对话机制、工具调用流程，以及子Agent协作模式。

---

## 1. 整体工作流程概览

### 1.1 任务入口分析

从`main.py`的CLI接口开始：

```python
def main(
    *args,
    task_id: str = "task_1",
    task: str = "Write a python code to say 'Hello, World!', use python to execute the code.",
    task_file_name: str = "",
    config_file_name: str = "",
):
```

**执行路径**：
```
CLI入口 → Hydra配置加载 → 异步任务执行 → 流水线创建 → Agent编排 → 结果输出
```

### 1.2 核心工作流阶段

根据`utils/trace_single_task.py`和`src/core/pipeline.py`的分析，完整工作流包含：

1. **初始化阶段**: 配置加载、组件创建、日志系统启动
2. **预处理阶段**: 输入解析、提示生成、工具发现
3. **执行阶段**: 多轮LLM-工具交互循环
4. **后处理阶段**: 结果格式化、答案提取、日志保存

---

## 2. 任务预处理流程

### 2.1 输入处理机制

在`orchestrator.py`的`run_main_agent`方法中：

```python
# 1. 处理输入
initial_user_content, task_description = process_input(
    task_description, task_file_name
)
```

**处理步骤**：
- **文件解析**: 支持多种文件格式的自动解析
- **内容提取**: 将文件内容转换为文本表示
- **任务增强**: 添加系统级任务指导

### 2.2 任务指导增强

MiroFlow会自动添加详细的任务指导：

```python
task_guidence = """
Your task is to comprehensively address the question by actively collecting detailed information from the web, and generating a thorough, transparent report. Your goal is NOT to rush a single definitive answer or conclusion, but rather to gather complete information and present ALL plausible candidate answers you find, accompanied by clearly documented supporting evidence, reasoning steps, uncertainties, and explicit intermediate findings.

User does not intend to set traps or create confusion on purpose. Handle the task using the most common, reasonable, and straightforward interpretation, and do not overthink or focus on rare or far-fetched interpretations.

Important considerations:
- Collect comprehensive information from reliable sources to understand all aspects of the question.
- Present every possible candidate answer identified during your information gathering, regardless of uncertainty, ambiguity, or incomplete verification.
- Explicitly document detailed facts, evidence, and reasoning steps supporting each candidate answer.
- Clearly flag and retain any uncertainties, conflicting interpretations, or alternative understandings.
...
"""
```

**关键设计思想**：
- **完整性优先**: 强调收集所有可能答案而非单一结论
- **透明度要求**: 要求明确记录推理过程和不确定性
- **反陷阱设计**: 明确指示用户没有恶意意图
- **错误容忍**: 允许任务描述本身存在错误

### 2.3 中文上下文适配

```python
if self.chinese_context:
    task_guidence += """
## 中文任务处理指导

如果任务涉及中文语境，请遵循以下指导：
- 信息收集策略：使用中文关键词进行网络搜索，优先浏览中文网页
- 思考过程：所有分析、推理、判断等思考过程都应使用中文表达
- 候选答案收集：对于中文问题，收集所有可能的中文答案选项
- 证据文档化：保持中文资源的原始格式，避免不必要的翻译
- 不确定性标注：使用中文清晰地标记任何不确定性、冲突信息
- 结果组织：以中文组织和呈现最终报告，使用恰当的中文术语
- 过程透明化：所有步骤描述、状态更新、中间结果等都应使用中文
"""
```

这种设计确保了跨语言的适配能力。

### 2.4 提示生成 (HINT Generation)

如果配置启用，会进行提示生成：

```python
if self.cfg.main_agent.input_process.hint_generation:
    try:
        hint_content = await extract_hints(
            task_description,
            self.cfg.main_agent.openai_api_key,
            self.chinese_context,
            self.add_message_id,
            self.cfg.main_agent.input_process.get("hint_llm_base_url", "https://api.openai.com/v1"),
        )
        hint_notes = f"\n\nBefore you begin, please review the following preliminary notes highlighting subtle or easily misunderstood points in the question, which might help you avoid common pitfalls during your analysis (for reference only; these may not be exhaustive):\n\n{hint_content}"
        original_text = initial_user_content[0]["text"]
        initial_user_content[0]["text"] = original_text + hint_notes
    except Exception as e:
        logger.error(f"Hint generation failed after retries: {str(e)}")
        hint_notes = ""
```

**提示生成的作用**：
- **错误预防**: 识别常见的理解错误
- **重点提醒**: 强调任务中的关键点
- **陷阱避免**: 帮助Agent避免常见陷阱

---

## 3. 主Agent执行循环详解

### 3.1 循环控制结构

```python
max_turns = self.cfg.main_agent.max_turns
if max_turns < 0:
    max_turns = sys.maxsize
turn_count = 0
task_failed = False

while turn_count < max_turns:
    turn_count += 1
    logger.debug(f"\n--- Main Agent Turn {turn_count} ---")
    self.task_log.save()
```

**循环控制特点**：
- **可配置限制**: 支持自定义最大轮数
- **无限制模式**: 设置为-1时无限制执行
- **状态跟踪**: 每轮都保存任务状态
- **失败标志**: 跟踪任务是否失败

### 3.2 LLM调用统一处理

每个回合的核心是LLM调用：

```python
assistant_response_text, should_break, tool_calls = await self._handle_llm_call_with_logging(
    system_prompt,
    message_history,
    tool_definitions,
    turn_count,
    f"Main agent turn {turn_count}",
    keep_tool_result=keep_tool_result,
    agent_type="main",
)
```

**调用流程**：
1. **消息ID处理**: 可选的消息ID生成避免缓存
2. **历史保存**: 调用前保存消息历史
3. **LLM请求**: 发送到具体的LLM提供商
4. **响应处理**: 解析响应文本和工具调用
5. **历史更新**: 调用后更新消息历史

### 3.3 消息ID管理机制

```python
if self.add_message_id:
    for message in message_history:
        if message.get("role") == "user":
            content = message.get("content")
            if isinstance(content, list):
                for content_item in content:
                    if content_item.get("type") == "text":
                        text = content_item["text"]
                        if not text.startswith("[msg_"):
                            message_id = _generate_message_id()
                            content_item["text"] = f"[{message_id}] {text}"
            elif isinstance(content, str):
                if not content.startswith("[msg_"):
                    message_id = _generate_message_id()
                    message["content"] = f"[{message_id}] {content}"
```

**消息ID设计**：
- **缓存破坏**: 避免LLM缓存影响结果一致性
- **格式标准化**: 统一的`[msg_xxxxxxxx]`格式
- **递增处理**: 只对没有ID的消息添加ID

### 3.4 工具调用检测与处理

```python
if (
    tool_calls is None
    or len(tool_calls) < 2
    or (len(tool_calls[0]) == 0 and len(tool_calls[1]) == 0)
):
    logger.debug("LLM did not request tool use, process ends.")
    break
```

**工具调用判断逻辑**：
- **空值检查**: 检查tool_calls是否为None
- **结构检查**: 确保tool_calls包含有效的工具调用和错误信息
- **终止条件**: 没有工具调用时视为任务完成

---

## 4. 工具执行流程详解

### 4.1 工具调用数量控制

```python
max_tool_calls = self.cfg.main_agent.max_tool_calls_per_turn
tool_calls_exceeded = len(tool_calls) > 0 and len(tool_calls[0]) > max_tool_calls
if tool_calls_exceeded:
    logger.warning(
        f"[ERROR] Single turn tool call count too high ({len(tool_calls[0])} calls), only processing first {max_tool_calls}"
    )
```

**控制机制**：
- **配置限制**: 每轮最大工具调用数量
- **超限警告**: 超出限制时发出警告
- **部分执行**: 只执行前N个工具调用

### 4.2 工具调用执行循环

```python
for call in tool_calls[0][:max_tool_calls]:
    server_name = call["server_name"]
    tool_name = call["tool_name"]
    arguments = call["arguments"]
    call_id = call["id"]

    call_start_time = time.time()
    try:
        if server_name.startswith("agent-"):
            # 子Agent调用
            sub_agent_result = await self.run_sub_agent(
                server_name, str(arguments), keep_tool_result
            )
            tool_result = {
                "server_name": server_name,
                "tool_name": tool_name,
                "result": sub_agent_result,
            }
        else:
            # 普通工具调用
            tool_result = await self.main_agent_tool_manager.execute_tool_call(
                server_name=server_name,
                tool_name=tool_name,
                arguments=arguments,
            )
    except Exception as e:
        tool_result = {
            "server_name": server_name,
            "tool_name": tool_name,
            "error": f"Tool call failed: {error_msg}",
        }
```

**执行特点**：
- **统一接口**: 子Agent和普通工具使用相同的调用格式
- **性能监控**: 记录每个工具调用的执行时间
- **错误隔离**: 单个工具失败不影响其他工具执行
- **结果标准化**: 统一的结果格式便于LLM处理

### 4.3 子Agent调用机制

当检测到`server_name.startswith("agent-")`时：

```python
sub_agent_result = await self.run_sub_agent(
    server_name, str(arguments), keep_tool_result
)
```

**子Agent特点**：
- **独立执行**: 拥有独立的执行环境和工具集合
- **异步调用**: 不阻塞主Agent的其他操作
- **结果集成**: 返回格式化的结果给主Agent

---

## 5. 子Agent工作流程

### 5.1 子Agent初始化

```python
async def run_sub_agent(
    self, sub_agent_name, task_description, keep_tool_result: int = -1
):
    logger.debug(f"\n=== Starting Sub Agent {sub_agent_name} ===")
    task_description += "\n\nPlease provide the answer and detailed supporting information of the subtask given to you."

    # 启动新的子Agent会话
    self.task_log.start_sub_agent_session(sub_agent_name, task_description)

    # 简化的初始用户内容（无文件附件）
    initial_user_content = [{"type": "text", "text": task_description}]
    message_history = [{"role": "user", "content": initial_user_content}]
```

**初始化特点**：
- **任务增强**: 自动添加结果要求说明
- **会话隔离**: 独立的会话ID和消息历史
- **简化输入**: 子Agent通常处理纯文本任务

### 5.2 子Agent工具配置

```python
# 获取子Agent工具定义
tool_definitions = await self._list_sub_agent_tools()
tool_definitions = tool_definitions.get(sub_agent_name, [])

# 生成子Agent系统提示
sub_agent_prompt_instance = _load_agent_prompt_class(
    self.cfg.sub_agents[sub_agent_name].prompt_class
)
system_prompt = sub_agent_prompt_instance.generate_system_prompt_with_mcp_tools(
    mcp_servers=tool_definitions,
    chinese_context=self.chinese_context,
)
```

**配置特点**：
- **专用工具**: 每个子Agent有专门的工具集合
- **独立提示**: 使用专门的提示词类
- **语言适配**: 支持中文上下文

### 5.3 子Agent执行循环

子Agent的执行循环与主Agent类似，但有特殊限制：

```python
max_turns = self.cfg.sub_agents[sub_agent_name].max_turns
if max_turns < 0:
    max_turns = sys.maxsize
turn_count = 0

while turn_count < max_turns:
    turn_count += 1
    # LLM调用和工具执行逻辑
    # ...
```

**控制特点**：
- **独立轮数限制**: 子Agent有自己的最大轮数
- **专用工具限制**: 可能有专门的工具调用限制
- **结果导向**: 更注重返回具体结果而非继续探索

### 5.4 子Agent总结机制

```python
# 使用上下文限制重试逻辑生成最终总结
final_answer_text = await self._handle_summary_with_context_limit_retry(
    system_prompt,
    sub_agent_prompt_instance,
    message_history,
    tool_definitions,
    f"Sub agent {sub_agent_name} final summary",
    task_description,
    task_failed,
    agent_type=sub_agent_name,
)
```

**总结特点**：
- **复用机制**: 使用与主Agent相同的总结重试逻辑
- **任务导向**: 专门针对子任务进行总结
- **失败容忍**: 即使执行失败也尽力生成结果

---

## 6. 结果处理和格式化

### 6.1 最终答案生成

主Agent循环结束后的总结过程：

```python
# 最终总结
self.task_log.log_step("final_summary", "Generating final summary")

final_answer_text = await self._handle_summary_with_context_limit_retry(
    system_prompt,
    main_agent_prompt_instance,
    message_history,
    tool_definitions,
    "Final summary generation",
    task_description,
    task_failed,
    agent_type="main",
    task_guidence=task_guidence,
)
```

**生成特点**：
- **上下文重试**: 使用智能的上下文限制重试机制
- **任务指导**: 包含原始任务指导信息
- **失败处理**: 即使过程中有失败也生成总结

### 6.2 答案提取机制

```python
if self.cfg.main_agent.output_process.final_answer_extraction:
    try:
        if "browsecomp-zh" in self.cfg.benchmark.name:
            extracted_answer = await extract_browsecomp_zh_final_answer(
                task_description,
                final_answer_text,
                self.cfg.main_agent.openai_api_key,
                self.cfg.main_agent.output_process.get("final_answer_llm_base_url", "https://api.openai.com/v1"),
            )
        else:
            extracted_answer = await extract_gaia_final_answer(
                task_description,
                final_answer_text,
                self.cfg.main_agent.openai_api_key,
                self.chinese_context,
                self.cfg.main_agent.output_process.get("final_answer_llm_base_url", "https://api.openai.com/v1"),
            )
```

**提取特点**：
- **基准适配**: 不同基准使用不同的提取策略
- **LLM辅助**: 使用另一个LLM调用进行答案提取
- **语言适配**: 中文基准使用专门的中文提取逻辑

### 6.3 输出格式化

```python
final_summary, final_boxed_answer = self.output_formatter.format_final_summary_and_log(
    final_answer_text, self.llm_client
)
```

**格式化输出**：
- **总结文本**: 人类可读的详细总结
- **方框答案**: 标准化的最终答案格式
- **日志记录**: 同时记录到任务日志中

---

## 7. 错误处理和恢复机制

### 7.1 上下文限制处理

```python
except ContextLimitError as e:
    logger.debug(f"⚠️ {purpose} context limit exceeded: {e}")
    self.task_log.log_step(
        f"{purpose.lower().replace(' ', '_')}_context_limit",
        f"{purpose} context limit exceeded: {str(e)}",
        "warning",
    )
    return None, True, "context_limit"
```

**处理策略**：
- **特殊返回**: 返回"context_limit"标识触发重试
- **警告记录**: 记录为警告级别日志
- **上层处理**: 由上层调用者决定重试策略

### 7.2 网络超时处理

```python
except asyncio.TimeoutError:
    logger.debug(f"⚠️ {purpose} timed out")
    self.task_log.log_step(
        f"{purpose.lower().replace(' ', '_')}_timeout",
        f"{purpose} timed out",
        "failed",
    )
    return None, True, None
```

**超时处理**：
- **异步兼容**: 使用asyncio.TimeoutError
- **终止执行**: 超时后终止当前操作
- **失败标记**: 标记为失败状态

### 7.3 通用异常处理

```python
except Exception as e:
    logger.debug(f"⚠️ {purpose} call failed: {e}")
    self.task_log.log_step(
        f"{purpose.lower().replace(' ', '_')}_error",
        f"{purpose} failed: {str(e)}",
        "failed",
    )
    return None, True, None
```

**通用处理**：
- **捕获所有异常**: 防止未处理异常崩溃
- **详细记录**: 记录完整的错误信息
- **优雅降级**: 返回空结果而非崩溃

---

## 8. 性能优化策略

### 8.1 工具调用并发

虽然当前实现是串行的，但架构支持并发：

```python
# 当前实现：串行执行
for call in tool_calls[0][:max_tool_calls]:
    tool_result = await self.main_agent_tool_manager.execute_tool_call(...)
```

**优化潜力**：
- **并行执行**: 独立工具可以并行调用
- **资源控制**: 控制并发数量避免资源耗尽
- **依赖分析**: 分析工具依赖关系优化执行顺序

### 8.2 消息历史管理

```python
message_history = self.llm_client.update_message_history(
    message_history, all_tool_results_content_with_id, tool_calls_exceeded
)
```

**历史管理特点**：
- **增量更新**: 只添加新的工具结果
- **格式适配**: 不同LLM提供商使用不同格式
- **大小控制**: 通过keep_tool_result控制历史长度

### 8.3 缓存和复用

- **工具定义缓存**: 避免重复获取工具定义
- **会话复用**: 浏览器会话的复用
- **配置缓存**: 配置信息的内存缓存

---

## 9. 总结

MiroFlow的Agent工作流体现了以下优秀设计：

1. **结构化执行**: 清晰的预处理-执行-后处理流程
2. **智能错误处理**: 多层次的错误检测和恢复机制
3. **灵活配置**: 高度可配置的执行参数
4. **可观测性**: 详细的执行日志和状态追踪
5. **扩展性**: 支持子Agent和自定义工具
6. **鲁棒性**: 完善的异常处理和降级策略

这种工作流设计使得MiroFlow能够可靠地处理复杂的研究任务，同时保持代码的可维护性和可扩展性。

---

*下一篇：MiroFlow技术博客系列(4): 关键技术实现*