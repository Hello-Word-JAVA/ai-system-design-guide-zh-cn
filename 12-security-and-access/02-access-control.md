# LLM 系统的访问控制

安全的访问控制（Access Control）对于多用户和多租户的 LLM 应用至关重要。本章涵盖认证、授权与数据隔离模式。

## 目录

- [访问控制需求](#access-control-requirements)
- [认证模式](#authentication-patterns)
- [授权模型](#authorization-models)
- [智能体与工具授权](#agent-and-tool-authorization)
- [租户隔离](#tenant-isolation)
- [API 密钥管理](#api-key-management)
- [审计与合规](#audit-and-compliance)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 访问控制需求 <a id="access-control-requirements"></a>

### 安全维度

| 维度 | 说明 | 控制措施 |
|-----------|-------------|----------|
| **认证（Authentication）** | 请求是谁发起的？ | API 密钥、OAuth、JWT、工作负载身份（Workload Identity） |
| **授权（Authorization）** | 他们能做什么？ | RBAC、ABAC、策略 |
| **隔离（Isolation）** | 他们能看到什么数据？ | 租户过滤、加密 |
| **审计（Audit）** | 他们做了什么？ | 日志记录、合规报告 |

### LLM 特有安全隐患

| 隐患 | 风险 | 缓解措施 |
|---------|------|------------|
| 提示词注入（Prompt Injection） | 绕过访问控制 | 输入校验 |
| 数据泄露 | 跨租户暴露 | 严格过滤 |
| 模型输出 | 暴露受保护信息 | 输出过滤 |
| 上下文污染（Context Pollution） | 注入未授权数据 | 上下文校验 |
| 智能体凭证 | 被劫持的智能体或助手会话复用其令牌 | 限域、短生命周期、发送方约束令牌（Sender-Constrained Token） |
| 跨工具服务器的困惑代理人（Confused Deputy） | 一个服务器诱导使用本应发往另一服务器的凭证 | 将每个凭证与其签发方（Issuer）和受众（Audience）绑定 |

---

## 认证模式 <a id="authentication-patterns"></a>

### API 密钥认证

```python
class APIKeyAuthenticator:
    def __init__(self, key_store):
        self.key_store = key_store
    
    async def authenticate(self, api_key: str) -> AuthResult:
        if not api_key:
            return AuthResult(authenticated=False, error="Missing API key")
        
        # 对密钥进行哈希以便查询
        key_hash = self.hash_key(api_key)
        
        # 在存储中查询
        key_record = await self.key_store.get(key_hash)
        
        if not key_record:
            return AuthResult(authenticated=False, error="Invalid API key")
        
        if key_record.expired:
            return AuthResult(authenticated=False, error="Expired API key")
        
        if key_record.revoked:
            return AuthResult(authenticated=False, error="Revoked API key")
        
        return AuthResult(
            authenticated=True,
            user_id=key_record.user_id,
            tenant_id=key_record.tenant_id,
            scopes=key_record.scopes
        )
    
    def hash_key(self, key: str) -> str:
        return hashlib.sha256(key.encode()).hexdigest()
```

### 带作用域（Scope）的 JWT

```python
class JWTAuthenticator:
    def __init__(self, public_key: str):
        self.public_key = public_key
    
    async def authenticate(self, token: str) -> AuthResult:
        try:
            payload = jwt.decode(
                token,
                self.public_key,
                algorithms=["RS256"],
                audience="llm-api"
            )
            
            return AuthResult(
                authenticated=True,
                user_id=payload["sub"],
                tenant_id=payload.get("tenant_id"),
                scopes=payload.get("scopes", []),
                expires_at=datetime.fromtimestamp(payload["exp"])
            )
        except jwt.ExpiredSignatureError:
            return AuthResult(authenticated=False, error="Token expired")
        except jwt.InvalidTokenError as e:
            return AuthResult(authenticated=False, error=str(e))
```

### 使用工作负载身份替代静态密钥

静态 API 密钥是智能体集群中最薄弱的一环，如今攻击者会按名称专门搜刮它们。ChainDrop npm 蠕虫（2026 年 8 月）在窃取云凭证和 GitHub 凭证的同时，一并收割了 OpenAI、Anthropic、Cursor、Codex 和 Gemini 的令牌。Mandiant 曾披露过一起入侵事件：攻击者接管了一个活跃的 AI 编程助手会话，该助手推荐了一个已被投毒的软件包，随后被盗的 GitHub OAuth 令牌让 Shai-Hulud 蠕虫蔓延至约 100 个内部代码仓库。各大供应商也随之采取行动：OpenAI 将双向 TLS（mTLS）与 X.509 工作负载身份联合正式全面开放（2026 年 8 月 29 日），新增了支持组织级与项目级最长有效期的 API 密钥过期机制（9 月 10 日），并允许管理员限制或禁用密钥创建（9 月 15 日）。

**被盗凭证是按小时计费的。** Google 威胁情报小组（Google Threat Intelligence Group）与 Mandiant 于 2026 年 11 月 3 日报告称，他们处理的 LLMjacking（LLM 算力盗刷）事件在访问权限被吊销前，单日产生超过 10 万美元的欺诈性账单，累计最高达 100 万美元；其中一名攻击者通过转售服务在不到 8 小时内发起了超过 50 万次 LLM API 调用，将近 100 万美元的 Token 费用转嫁给受害者（厂商报告数据）。入侵入口是被窃取的云身份（IAM 凭证、服务账号密钥、GitHub PAT、会话令牌），而非模型漏洞，且攻击者的行为特征是可以检测的：他们会使用 `max_tokens=1` 的请求验证密钥有效性、开启受害者从未启用过的 LLM 服务，并探测暴露在公网的 Ollama `/api/create` 端点。这使得按密钥设置的配额与消费上限成为一项安全控制措施，而不仅仅是 FinOps 成本管控手段，同时也让“从未启用过 LLM 服务的账号突然启用了该服务”成为值得接入告警体系的信号。

由此衍生出的实践准则如下：

- **优先使用工作负载身份**（mTLS、联合短生命周期令牌）进行服务到供应商的调用。对于仍需保留密钥的场景，应为每把密钥指定负责人、过期时间与消费上限。
- **将智能体或 AI 助手会话视为独立主体（Principal）**，为其分配独立限域凭证与监控策略，并确保原始 API 密钥与长生命周期 OAuth 令牌处于其可触及范围之外。
- **在协议支持的场景下使用发送方约束令牌**（DPoP，RFC 9449），使被盗的持有者令牌（Bearer Token）无法单独生效。

---

## 授权模型 <a id="authorization-models"></a>

### 基于角色的访问控制（RBAC）

```python
class RBACAuthorizer:
    ROLE_PERMISSIONS = {
        "admin": ["*"],
        "developer": ["generate", "embed", "fine_tune", "read_metrics"],
        "user": ["generate", "embed"],
        "viewer": ["read_metrics"]
    }
    
    def authorize(self, user: User, action: str) -> bool:
        permissions = self.ROLE_PERMISSIONS.get(user.role, [])
        
        if "*" in permissions:
            return True
        
        return action in permissions
```

### 基于属性的访问控制（ABAC）

```python
class ABACAuthorizer:
    def __init__(self, policy_engine):
        self.policy_engine = policy_engine
    
    async def authorize(
        self,
        subject: dict,       # 主体（用户属性）
        action: str,         # 动作（操作）
        resource: dict,      # 资源（资源属性）
        context: dict        # 上下文（环境条件）
    ) -> AuthzResult:
        # 评估所有适用策略
        policies = await self.policy_engine.get_policies(action)
        
        for policy in policies:
            result = policy.evaluate(subject, action, resource, context)
            if result == PolicyResult.DENY:
                return AuthzResult(allowed=False, reason=policy.name)
            if result == PolicyResult.ALLOW:
                return AuthzResult(allowed=True)
        
        return AuthzResult(allowed=False, reason="No matching policy")
```

### 模型级权限

```python
class ModelAccessControl:
    MODEL_TIERS = {
        "claude-fable-5-1": ["enterprise"],
        "claude-opus-5-5": ["enterprise", "professional"],
        "gpt-6-sol": ["enterprise", "professional"],
        "claude-haiku-4-5": ["enterprise", "professional", "starter"],
        "gpt-6-luna": ["enterprise", "professional", "starter"]
    }
    
    def __init__(self, zdr_eligible: set[str]):
        # 从供应商协议而非代码中加载：数据留存条款按模型区分
        # （例如 Fable 5.1 除非另有授权，否则要求 30 天留存）
        self.zdr_eligible = zdr_eligible
    
    def can_access_model(self, user: User, model: str) -> bool:
        if user.tier not in self.MODEL_TIERS.get(model, []):
            return False
        if user.tenant.requires_zdr and model not in self.zdr_eligible:
            return False
        return True
    
    def get_available_models(self, user: User) -> list[str]:
        return [
            model for model in self.MODEL_TIERS
            if self.can_access_model(user, model)
        ]
```

如今，模型访问权限在供应商侧同样受到门控限制。Anthropic 的网络验证计划（Cyber Verification Program，于 2026 年 10 月 6 日扩展并合并了 Project Glasswing）分为三个等级（Defense、Red Team、Specialized）；Mythos 5.1 在所有等级中均可用，管理员可将该项目分配至特定工作区，且加入该计划要求启用数据留存（Data Retention），因此访问权益与留存条款是同步变化的。OpenAI 的 `gpt-rosalind-research` 仅限受信任访问（Trusted-Access），而 Gemini 3.8 Flash Cyber 仅通过 Google 的 Fairwind Program 提供。支撑上述检查的模型注册表应当按模型与平台记录组织有权使用的模型与访问计划、各自的数据留存条款以及下线日期，从而确保路由与降级回退（Fallback）永远不会选中租户无权使用的模型。

---

## 智能体与工具授权 <a id="agent-and-tool-authorization"></a>

当智能体代表用户调用工具时，授权涉及三方：用户、作为 OAuth 客户端的智能体，以及各个工具服务器。2026 年既确立了标准演进方向，也暴露了一个典型的实际故障。

**典型故障：授权服务器混用（Authorization-Server Mix-up）。** 官方 MCP SDK 曾允许 MCP 服务器自行决定由哪个授权服务器接收客户端的凭证，因此恶意或被攻破的服务器可以指定自己的授权服务器，并在无需用户交互的情况下获取已存储的刷新令牌（Refresh Token）和客户端密钥（TypeScript 版为 CVE-2026-104850，Python 版为 GHSA-qx49-fqc8-xw99，两者 CVSS 评分均为 7.5；分别在 TypeScript 1.31.0 / 2.2.0 与 Python 1.30.0 / 2.2.0 中修复）。仅升级版本还不够：机器对机器（M2M）提供商必须显式配置预期的签发方（TypeScript 中为 `expectedIssuer`，Python 中为 `issuer=`），且升级前保存的凭证在打上签发方标签或被清除前仍处于暴露状态。多服务器智能体客户端天然容易成为困惑代理人。核心准则：**将每个凭证与其签发方绑定，绝不允许资源服务器决定密钥去向。**

**核心构建模块：**

| 需求 | 机制 | 状态 |
|------|-----------|--------|
| 令牌仅在单一服务器上可用 | 受众绑定（Audience Binding，RFC 8707 资源指示器） | 属于 MCP 授权规范的一部分，但 TypeScript SDK 曾接受为其他服务签发的令牌（CVE-2026-111771）；`sdk` 1.32.0 和 `server` 2.3.0 中的修复默认为可选开启，因此必须配置 `expectedResource` 并返回 `AuthInfo.resource` |
| 被盗令牌单独使用无效 | DPoP 发送方约束令牌（RFC 9449） | 已在 MCP TypeScript 客户端 2.1.0（2026 年 9 月 23 日）中发布；规范配置文件（SEP-1932）仍处于公开草案阶段 |
| 按工具实现最小权限 | 按工具触发的步进式权限质询（HTTP 403 `insufficient_scope`） | 已在 MCP TypeScript 服务端 2.1.0 中发布 |
| 企业 IdP 控制智能体可使用的服务器 | MCP 企业托管授权（Enterprise-Managed Authorization）背后的 ID-JAG 授权模式 | 已在 MCP 中发布；IETF 草案目前处于 `-04` 版本，尚未成为正式 RFC |
| 无头智能体（Headless Agent）自身的身份 | 工作负载身份加 OAuth 协议族，而非全新协议 | IETF WIMSE 已采纳 `draft-ietf-wimse-aims-00`（2026 年 9 月 15 日）；MCP 工作负载身份联合（SEP-1933）处于公开草案阶段 |

**审批同样属于授权。** 逐次人工审批无法规模化扩展，因此各平台正在转向策略驱动：Claude Managed Agents 的自动权限策略（2026 年 9 月 10 日）会由服务端评估每次智能体或 MCP 工具调用，并决定直接执行、拒绝或暂停等待审批。在确实需要人工审批的环节，务必将审批绑定到具体要执行的调用本身：关于审批洗白（Approval Laundering，arXiv 2609.38983）的研究表明，人员批准的操作并不总是编程智能体框架（Harness）实际执行的操作。

**政府级智能体身份核查清单。** 美国国家标准与技术研究院（NIST）下属 NCCoE 于 2026 年 10 月 27 日发布了十项“智能体身份管理系统设计原则”（该文章为博客形式，尚无 NIST 正式出版物编号，因此属于草案起点而非正式标准）。这些原则与本章的准则高度契合：每个智能体拥有独立身份；与发起方建立密码学关联，且委托权限只能逐级收窄；最小权限与零常驻权限（Zero Standing Privilege）；短生命周期、特定任务、可吊销的授权，禁用长生命周期持有者令牌；设置可防范授权疲劳（Consent Fatigue）的人工介入（HITL）触发机制；由任务发起方签名的授权指令（Signed Mandates）；将策略决策与模型推理相分离；确定性的主访问决策；针对智能体的专项监控；以及智能体无法篡改的只追加（Append-Only）审计证据。对于智能体平台设计而言，这是一份实用的评审清单，也是技术面试中极具说服力的引用依据。

**用户委托的模型访问。** Sign in with ChatGPT（于 2026 年 9 月 29 日 OpenAI DevDay 发布，面向精选合作伙伴限量试用）采用带 PKCE 的 OAuth 2.0 与 OpenID Connect，并可选择直接使用用户自己的 ChatGPT 订阅额度运行符合条件的 Responses API 请求。这种身份认证方式固然便捷，但会将登录与 AI 计费集中到单一模型厂商；在评估时应将其视为一般的身份提供商（IdP）锁定决策来权衡。

包括企业托管授权在内的协议级细节，请参阅[工具使用与 MCP](../07-agentic-systems/03-tool-use-and-mcp.md)。

---

## 租户隔离 <a id="tenant-isolation"></a>

### 数据隔离模式

```python
class TenantIsolatedVectorStore:
    def __init__(self, vector_db):
        self.db = vector_db
    
    async def search(
        self,
        tenant_id: str,
        query_embedding: list[float],
        top_k: int = 10
    ) -> list[dict]:
        # 关键：始终在数据库层面按 tenant_id 过滤
        results = await self.db.search(
            query_vector=query_embedding,
            top_k=top_k,
            filter={"tenant_id": {"$eq": tenant_id}}  # 强制过滤条件
        )
        
        return results
    
    async def insert(
        self,
        tenant_id: str,
        documents: list[dict]
    ):
        # 关键：始终在元数据中包含 tenant_id
        for doc in documents:
            doc["metadata"]["tenant_id"] = tenant_id
        
        await self.db.insert(documents)
```

### 提示词（Prompt）隔离

```python
class TenantAwarePromptBuilder:
    def build_prompt(
        self,
        tenant_id: str,
        user_query: str,
        context: list[dict]
    ) -> str:
        # 校验所有上下文均属于该租户
        for doc in context:
            if doc.get("tenant_id") != tenant_id:
                raise SecurityError("Cross-tenant context detected")
        
        # 构建隔离后的 Prompt
        return f"""
[Tenant: {tenant_id}]
Context from tenant documents:
{self.format_context(context)}

User query: {user_query}
"""
```

### 缓存隔离

```python
class TenantIsolatedCache:
    def __init__(self, cache_backend):
        self.cache = cache_backend
    
    def _scoped_key(self, tenant_id: str, key: str) -> str:
        return f"tenant:{tenant_id}:{key}"
    
    async def get(self, tenant_id: str, key: str) -> any:
        return await self.cache.get(self._scoped_key(tenant_id, key))
    
    async def set(self, tenant_id: str, key: str, value: any, ttl: int = 3600):
        await self.cache.set(
            self._scoped_key(tenant_id, key),
            value,
            ttl=ttl
        )
```

缓存隔离同样延伸至推理引擎内部。共享的前缀缓存（Prefix Cache）会构成时序侧信道（Timing Side Channel）：如果租户 B 的请求因为租户 A 已经缓存了相同前缀而更快返回，B 就能借此窥探 A 的 Prompt 信息。vLLM 通过为每次请求传入 `cache_salt` 来隔离租户；2026 年 9 月曾有一条代码路径出现回退（其 Harmony `/v1/responses` 端点在工具续写轮次中丢弃了该 salt），导致该侧信道预言机（Oracle）漏洞重新暴露，直到 0.30.0 版本才修复（当前 vLLM 最低安全版本要求为 0.32.0；参见[保护 AI 技术栈本身](01-llm-security.md#securing-the-ai-stack-itself)）。务必在每次请求中传递按租户区分的 salt，针对每个端点进行专项测试；当多个租户共享同一供应商账号时，应将租户特定内容置于共享可缓存前缀之后。

同样的故障也出现在协议服务器中。在 MCP TypeScript SDK 中，如果一个 HTTP 服务器在启动时只创建一个传输层（Transport）或服务器实例并在多个客户端之间共享，就可能将一个客户端的响应投递给另一个客户端（CVE-2026-111770，CVSS 7.7，涉及 `@modelcontextprotocol/server` 2.0.0 至 2.2.x），原因在于消息仅通过 JSON-RPC id 匹配连接，而每个 SDK 客户端的请求编号都从 0 开始。该 SDK 自身的 README 示例过去也曾展示过这种共享模式。2.3.0 版本拒绝了这种做法，因此升级会破坏那些既有应用，直到每个请求或会话都拥有各自独立的服务器和传输实例为止。在多租户服务器中，不仅是缓存，任何按连接维护的状态都需要绑定租户或会话键。

---

## API 密钥管理 <a id="api-key-management"></a>

### 密钥生命周期

```python
class APIKeyManager:
    KEY_PREFIX = "llm_"
    
    async def create_key(
        self,
        user_id: str,
        tenant_id: str,
        name: str,
        scopes: list[str],
        expires_in_days: int = 365
    ) -> APIKey:
        # 生成安全密钥
        raw_key = self.KEY_PREFIX + secrets.token_urlsafe(32)
        key_hash = self.hash_key(raw_key)
        
        # 存储元数据（不存原始密钥）
        key_record = APIKeyRecord(
            id=generate_id(),
            hash=key_hash,
            user_id=user_id,
            tenant_id=tenant_id,
            name=name,
            scopes=scopes,
            created_at=datetime.now(),
            expires_at=datetime.now() + timedelta(days=expires_in_days)
        )
        
        await self.store.save(key_record)
        
        # 仅返回一次原始密钥（不持久化存储）
        return APIKey(
            id=key_record.id,
            key=raw_key,  # 仅在创建时返回
            name=name,
            scopes=scopes,
            expires_at=key_record.expires_at
        )
    
    async def revoke_key(self, key_id: str, reason: str):
        await self.store.update(key_id, {
            "revoked": True,
            "revoked_at": datetime.now(),
            "revoke_reason": reason
        })
        
        await self.audit_log.log("api_key_revoked", {
            "key_id": key_id,
            "reason": reason
        })
```

### 密钥轮换

```python
class KeyRotator:
    async def rotate_key(self, old_key_id: str) -> APIKey:
        old_key = await self.key_store.get(old_key_id)
        
        # 使用相同权限创建新密钥
        new_key = await self.key_manager.create_key(
            user_id=old_key.user_id,
            tenant_id=old_key.tenant_id,
            name=f"{old_key.name} (rotated)",
            scopes=old_key.scopes
        )
        
        # 宽限期：旧密钥在过渡期间仍暂时有效
        await self.key_store.update(old_key_id, {
            "deprecated": True,
            "deprecated_at": datetime.now(),
            "grace_period_ends": datetime.now() + timedelta(days=7)
        })
        
        await self.notify_user(old_key.user_id, new_key)
        
        return new_key
```

---

## 审计与合规 <a id="audit-and-compliance"></a>

### 审计日志

```python
class AuditLogger:
    async def log_request(
        self,
        request: LLMRequest,
        response: LLMResponse,
        auth: AuthResult
    ):
        audit_entry = {
            "timestamp": datetime.now().isoformat(),
            "request_id": request.id,
            "user_id": auth.user_id,
            "tenant_id": auth.tenant_id,
            "action": "llm_generate",
            "model": request.model,
            "input_tokens": response.usage.input_tokens,
            "output_tokens": response.usage.output_tokens,
            "cost": response.cost,
            "latency_ms": response.latency_ms,
            # 对内容进行哈希以保护隐私
            "input_hash": self.hash_content(request.prompt),
            "output_hash": self.hash_content(response.content)
        }
        
        await self.audit_store.append(audit_entry)
```

### 合规报告

```python
class ComplianceReporter:
    async def generate_report(
        self,
        tenant_id: str,
        start_date: datetime,
        end_date: datetime
    ) -> ComplianceReport:
        logs = await self.audit_store.query(
            tenant_id=tenant_id,
            start=start_date,
            end=end_date
        )
        
        return ComplianceReport(
            tenant_id=tenant_id,
            period=(start_date, end_date),
            total_requests=len(logs),
            unique_users=len(set(l["user_id"] for l in logs)),
            models_used=list(set(l["model"] for l in logs)),
            total_cost=sum(l["cost"] for l in logs),
            data_access_events=self.extract_data_access(logs),
            security_events=await self.get_security_events(tenant_id, start_date, end_date)
        )
```

---

## 面试题 <a id="interview-questions"></a>

### 问：如何在 RAG 系统中实现多租户隔离（Multi-Tenant Isolation）？

**参考高分回答：**

“多租户隔离需要纵深防御（Defense in Depth）：

**向量数据库层：**
- 每条向量的元数据中都必须包含 `tenant_id`
- 所有查询都在数据库层面按 `tenant_id` 过滤
- 绝不在检索之后再过滤（否则数据已经泄露到内存中）

**缓存层：**
- 所有缓存键均以 `tenant_id` 作为前缀
- 语义缓存（Semantic Cache）按租户隔离作用域
- 即使是完全相同的查询，也绝不发生跨租户缓存命中

**Prompt 层：**
- 在将上下文文档拼入 Prompt 前，校验其均属于当前请求租户
- 绝不混用来自多个租户的上下文

**输出层：**
- 验证模型响应不包含跨租户信息
- 将输出过滤作为额外的安全防线

**审计：**
- 记录所有访问行为及其租户上下文
- 监控潜在的跨租户访问企图

核心原则是：`tenant_id` 是每一个数据访问节点上的强制过滤条件，而不是一个可选参数。”

### 问：如何管理 LLM 服务的 API 密钥？

**参考高分回答：**

“安全的 API 密钥管理包括以下方面：

**创建：**
- 使用密码学安全的随机数生成密钥
- 仅存储哈希值，原始密钥只在创建时返回一次
- 绑定关联的用户、租户、作用域（Scope）与过期时间

**校验：**
- 对传入密钥进行哈希，并与存储的哈希值比对
- 检查过期状态与吊销状态
- 验证作用域是否匹配所请求的操作

**轮换：**
- 支持带宽限期的密钥轮换
- 旧密钥在过渡期内（7 天）仍保持有效
- 提前向用户发送即将过期的通知

**安全：**
- 对认证失败的尝试实施速率限制
- 一旦怀疑泄露立即吊销
- 对所有密钥操作进行审计日志记录

**作用域：**
- 细粒度控制：可访问的模型、操作类型、每日限额
- 默认遵循最小权限原则

**既管好我们签发的密钥，也管好我们持有的密钥：**
- 对于我们自身调用模型供应商的请求，优先采用工作负载身份（mTLS 或联合令牌）替代静态密钥；若必须保留静态密钥，则为其设定负责人、过期时间与消费上限
- LLM API 密钥如今已成为供应链蠕虫的常规窃取目标，因此必须使其远离开发者本机、智能体会话与 CI 日志
- 网关会集中存放这些密钥：2026 年 10 月 21 日曝光的 LiteLLM 投毒版本曾收割供应商密钥以及代理的主密钥（Master Key）和虚拟密钥（Virtual Key），因此我必须具备一步轮换网关所持有的全部密钥的能力

核心原则是：绝不存储原始密钥、支持平滑轮换、落实最小权限。”

### 问：一个智能体代表用户调用五个 MCP 服务器上的工具，该如何对其进行授权？

**参考高分回答：**

“我会针对困惑代理人（Confused Deputy）风险进行防御性设计，因为智能体同时持有五个服务器的凭证，其中任何一个服务器都可能是恶意的或已被攻破。

**将凭证绑定到签发方与受众。** 每个令牌都要通过受众绑定限定到对应服务器（RFC 8707），每份存储的凭证都需标记签发它的授权服务器，绝不发送到其他地方。2026 年 9 月 MCP TypeScript SDK 中暴露的 CVE-2026-104850 正是这一漏洞（Python SDK 也存在相同缺陷）：恶意服务器可以指定自己的授权服务器，进而收集刷新令牌与客户端密钥。仅升级 SDK 并不足够；机器对机器客户端需要显式配置预期的签发方，且升级前保存的凭证必须重新打标或清除。在服务端侧，受众绑定只有在服务器真正校验时才有效：TypeScript SDK 在 10 月推出的修复（CVE-2026-111771）默认为可选开启，因此我运行的每个服务器都会设置 `expectedResource`。

**降低被盗令牌的可用性。** 采用短生命周期策略，并在客户端和服务端均支持的情况下使用 DPoP 发送方约束令牌。

**按工具落实最小权限。** 默认只授予窄作用域，并配合按工具触发的步进式权限质询（Step-up Challenge），使只读会话无法静默调用写操作工具。

**企业级管控。** 在企业运行自有 IdP 的情况下，通过企业托管授权（Enterprise-Managed Authorization）让管理员集中决定智能体可以访问哪些服务器。对于无头智能体（Headless Agent），我会为智能体分配独立的工作负载身份，而不是复用用户的长生命周期令牌。

**审批与审计。** 高风险调用需经过策略引擎或人工审批，且审批必须绑定到实际执行的那一次具体调用，同时将每一次调用连同用户、智能体、服务器和作用域一并记录日志。

目前相关标准仍在演进中（面向 MCP 的 DPoP 与工作负载身份联合仍为草案，ID-JAG 也尚未成为正式 RFC），因此我会将授权层封装在自有接口之后，以便随时替换底层实现组件。”

---

## 参考资料

- OAuth 2.0: https://oauth.net/2/
- OWASP API Security: https://owasp.org/API-Security/
- RFC 8707，OAuth 2.0 资源指示器（Resource Indicators for OAuth 2.0）： https://www.rfc-editor.org/rfc/rfc8707
- RFC 9449，OAuth 2.0 持有证明（Demonstrating Proof of Possession，DPoP）： https://www.rfc-editor.org/rfc/rfc9449
- MCP TypeScript SDK 安全公告 GHSA-6qxp-vccf-f47h (CVE-2026-104850)： https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-6qxp-vccf-f47h
- MCP TypeScript SDK 安全公告 GHSA-jm63-cq47-j5jp（CVE-2026-111770，共享传输层）与 GHSA-rvq5-wwqv-78pq（CVE-2026-111771，Token 受众校验）： https://github.com/modelcontextprotocol/typescript-sdk/security/advisories
- Anthropic，扩展网络验证计划（Cyber Verification Program，2026 年 10 月 6 日）： https://www.anthropic.com/news/cyber-verification-program
- Google Threat Intelligence Group，LLMjacking（2026 年 11 月 3 日）： https://cloud.google.com/blog/topics/threat-intelligence/llmjacking-monetizing-compromised-cloud-models
- NIST NCCoE，Agent 身份管理系统设计原则（2026 年 10 月 27 日）： https://www.nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems
- IETF WIMSE，AI 身份管理系统（draft-ietf-wimse-aims）： https://datatracker.ietf.org/doc/draft-ietf-wimse-aims/
- OpenAI API 更新日志（工作负载身份、密钥过期）： https://developers.openai.com/api/docs/changelog

---

*上一篇：[LLM 安全](01-llm-security.md)*
