<!-- slate-agent-kit:common -->
# Model choice

Follow user then prefs. Otherwise use external backend defaults or the cheapest suitable listed model at starting effort for scoped work. Select it explicitly where possible. Never go below starting effort where configurable. Use high for design and xhigh or max only with measured benefit. Keep scope and checks identical across tiers. Parallelize independent tasks only.

Use secondary_model pool aliases or inherit the session without a pool. Start high. kimi-for-coding for routine work, k3-256k for hard reasoning, k3 for longer context at twice the quota. kimi-for-coding-highspeed with thinking costs about 3x. Thinking off routes K3 to K2.8 Preview. Switching model or effort drops cache.
