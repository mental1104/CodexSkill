---
name: note-visual-preservation
description: Compatibility entry for existing archive and note workflows that preserve or improve visual material. Delegate to document-visual-enhancement, the single owner of visual creation, annotation, preservation and attachment rules.
---

# 笔记视觉保真兼容入口

本名称保留给已有归档流程和历史调用。视觉增强、注解、保真、SVG/HTML 附件及质量约束由 [document-visual-enhancement](../document-visual-enhancement/SKILL.md) 统一维护。调用本入口时先实际读取该 Skill（从已安装 Skill 或当前仓库的对应目录解析），再按主文档流程的授权范围执行。无需重复执行两个 Skill；不要在此维护独立规则。

归档仍遵守 ROUTER 的主笔记类型、结构审批及收藏范围，不因视觉保真而改写原文。若通用 Skill 无法读取，报告缺口，保留可取得的原始资料，不声称完成其规则。
