---
name: Joomla design rules
description: Joomla design edit rules. Use when editing Joomla source from Design Mode or for design changes in that stack.
trigger: manual
---
# Joomla: Design Mode edit rules

Joomla site template. Change markup through layout overrides in templates/<template>/html/ (copy the core layout there first), never in components/ or modules/.
Styles go in the template's media folder (media/templates/site/<template>/css/user.css for Cassiopeia).
Articles and module content are database content: edit them in the Joomla administrator.
