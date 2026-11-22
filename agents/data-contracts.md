# Data Contracts — Diamond Marketing

各階段 JSON 產出的 Schema 定義。

## information.json

```json
{
  "stage": "information",
  "project_id": "string",
  "generated_at": "ISO8601",
  "company": {
    "name": "string",
    "legal_name": "string | null",
    "founded": "string | null",
    "headquarters": "string | null",
    "employee_count": "number | null",
    "annual_revenue": "string | null",
    "website": "string",
    "description": "string"
  },
  "product": {
    "name": "string",
    "category": "string",
    "description": "string",
    "key_features": ["string"],
    "pricing_model": "string",
    "competitive_advantages": ["string"],
    "limitations": ["string"]
  },
  "market": {
    "industry": "string",
    "market_size": "string | null",
    "growth_rate": "string | null",
    "trends": ["string"],
    "regulations": ["string"]
  },
  "competition": {
    "direct_competitors": [{"name": "string", "strengths": ["string"], "weaknesses": ["string"]}],
    "substitutes": ["string"],
    "competitive_position": "string"
  },
  "customers": {
    "target_segments": [{"name": "string", "size": "string", "needs": ["string"], "pain_points": ["string"]}],
    "buying_process": "string",
    "decision_makers": ["string"]
  },
  "swot": {
    "strengths": ["string"],
    "weaknesses": ["string"],
    "opportunities": ["string"],
    "threats": ["string"],
    "so_pairings": [{"strength": "string", "opportunity": "string", "action": "string"}]
  },
  "positioning": {
    "value_proposition": "string",
    "brand_pillars": ["string"],
    "target_customer_statement": "string"
  },
  "sources": [{"id": "SRC-###", "name": "string", "type": "string", "url": "string | null"}],
  "conclusions": [{"id": "CLM-###", "statement": "string", "confidence": "high|medium|low", "status": "verified|unverified"}],
  "gaps": ["string"],
  "missing_fields": ["string"]
}
```

## insights.json

```json
{
  "stage": "insights",
  "project_id": "string",
  "generated_at": "ISO8601",
  "market_stage": {
    "stage": "early_market|chasm|bowling_alley|tornado|main_street|sunset",
    "rationale": "string",
    "adopter_profile": "string"
  },
  "four_p": {
    "product": {"strategy": "string", "adaptations": ["string"]},
    "price": {"strategy": "string", "adaptations": ["string"]},
    "promotion": {"strategy": "string", "adaptations": ["string"]},
    "place": {"strategy": "string", "adaptations": ["string"]}
  },
  "four_c_check": {
    "customer_value": "string",
    "cost_to_customer": "string",
    "convenience": "string",
    "communication": "string"
  },
  "positioning": {
    "capability": {"strengths": ["string"], "gaps": ["string"]},
    "market": {"porters_five": {"rivalry": "string", "new_entrants": "string", "substitutes": "string", "supplier_power": "string", "buyer_power": "string"}},
    "customer": {"segments": ["string"], "mindset": "string"},
    "value_proposition": "string"
  },
  "imc": {
    "one_voice": "string",
    "matrix": [{"channel": "string", "message": "string", "frequency": "string", "kpi": "string"}],
    "content_rules": ["string"]
  },
  "crm": {
    "scope": "all_interacted",
    "trust_building": ["string"],
    "metrics": {"active_rate": "string | null", "repurchase_rate": "string | null"},
    "key_corrections": ["string"]
  },
  "qbq": [{"question": "string", "hypothesis": "string", "verification_method": "string"}],
  "arc": {
    "acquisition": {"goal": "string", "verification": "string"},
    "retention": {"goal": "string", "verification": "string"},
    "conversion": {"goal": "string", "verification": "string"}
  },
  "sources": [{"id": "SRC-###", "name": "string"}],
  "gaps": ["string"]
}
```

## intention.json / roi-scenarios.json

```json
{
  "stage": "intention",
  "project_id": "string",
  "generated_at": "ISO8601",
  "ltv_estimates": [{"segment": "string", "ltv_cny": "number", "retention_rate": "number", "period_years": "number", "discounted": "boolean"}],
  "abc_costs": [{"activity": "string", "cost_cny": "number", "includes_labor": "boolean"}],
  "roi_scenarios": [{"scenario": "optimistic|baseline|pessimistic", "revenue_cny": "number", "cost_cny": "number", "roi": "number", "break_even_months": "number"}],
  "smart_goals": [{"goal": "string", "baseline": "string", "target": "string", "deadline": "string", "kpi": "string"}],
  "kpi_system": {"process_kpis": [{"name": "string", "target": "string"}], "outcome_kpis": [{"name": "string", "target": "string"}]},
  "gaps": ["string"]
}
```

## initiative.json / wbs.json

```json
{
  "stage": "initiative",
  "project_id": "string",
  "generated_at": "ISO8601",
  "arc_axes": {
    "acquisition": {"focus": "string", "verification": "string"},
    "retention": {"focus": "string", "verification": "string"},
    "conversion": {"focus": "string", "verification": "string"}
  },
  "subtasks": [{"id": "ARC-A1-###", "purpose": "string", "acceptance_criteria": "string", "ai_tools": ["string"], "data_methods": ["string"]}],
  "wbs": [{"task_id": "WBS-###", "parent_subtask": "string", "action": "string", "target": "string", "message": "string", "cta": "string", "resources": ["string"], "dependencies": ["WBS-###"]}],
  "tool_recommendations": [{"need": "string", "candidates": [{"name": "string", "verified": "boolean", "source": "string"}], "recommendation": "string"}],
  "gaps": ["string"]
}
```

## implementation.json / schedule.json / checkpoints.json

```json
{
  "stage": "implementation",
  "project_id": "string",
  "generated_at": "ISO8601",
  "timeline": {"start_week": "number", "total_weeks": "number", "milestones": [{"week": "number", "name": "string", "deliverable": "string"}]},
  "tasks": [{"task_id": "string", "owner": "string", "start_week": "number", "end_week": "number", "deliverable": "string", "status": "planned"}],
  "resources": {"labor": [{"role": "string", "hours_per_week": "number"}], "budget": [{"item": "string", "amount_cny": "number"}], "tools": ["string"], "authorizations": ["string"]},
  "checkpoints": [{"id": "CKP-###", "week": "number", "description": "string", "status": "pending"}],
  "consistency_check": {"wbs_coverage": "number", "budget_aligned": "boolean", "issues": ["string"]},
  "risks": [{"rank": "number", "description": "string", "probability": "high|medium|low", "impact": "string", "mitigation": "string"}],
  "gaps": ["string"]
}
```

## dashboard.json

```json
{
  "stage": "master",
  "project_id": "string",
  "generated_at": "ISO8601",
  "diamond_nodes": [{"stage": "string", "status": "string", "summary": "string", "evaluation": "string"}],
  "kpi_summary": [{"name": "string", "baseline": "string", "target": "string", "actual": "string | null", "actual_note": "string | null"}],
  "roi_visualization": [{"scenario": "string", "roi": "number", "revenue_cny": "number", "cost_cny": "number"}],
  "gaps_summary": ["string"],
  "next_steps": ["string"]
}
```