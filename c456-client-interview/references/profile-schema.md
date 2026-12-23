# 客户画像 JSON 输出格式

每次采访完成后，输出一个标准化的客户画像 JSON：

```json
{
  "client": {
    "name": "客户名称/代号",
    "product": "产品一句话描述",
    "valueProposition": "用户为什么付费",
    "businessModel": "subscription | course | consulting | ecommerce | ads | other",
    "revenueScale": "pre-revenue | early | growing | scaled",
    "competitiveEdge": "核心竞争优势",
    "primaryGoal": "首要诉求"
  },
  "audience": {
    "type": "individual | enterprise | developer | manager | mixed",
    "scale": "small | medium | large",
    "techLevel": "none | basic | technical | expert",
    "platforms": ["平台1", "平台2"],
    "language": "zh | en | both",
    "region": "china | global | specific"
  },
  "capability": {
    "techLevel": "none | basic | technical | expert",
    "timeBudget": "每周小时数",
    "marketingBudget": "每月美元数",
    "existingAssets": ["asset1", "asset2"],
    "toolStack": ["tool1", "tool2"]
  },
  "expectation": {
    "goal30d": "30天目标",
    "goal90d": "90天目标",
    "kpi": "衡量标准",
    "concerns": "主要顾虑",
    "deliveryFormat": "daily-list | weekly-analysis | full-playbook"
  }
}
```
