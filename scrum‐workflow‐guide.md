#  Scrum Workflow & Issue Management

This project follows a **Scrum-based workflow** for managing Epics, User Stories, Tasks, and Bugs.  
This README explains how to organize, track, and complete work items consistently.

---

##  Work Hierarchy

We organize work into four levels:

| Level          | Description                                      |
|----------------|--------------------------------------------------|
| **Epic**       | Large initiative grouping multiple user stories  |
| **User Story** | Feature requirement (functional flow)            |
| **Task**       | Smallest deliverable item                        |
| **Subtask**    | Tiny step inside a task                          |

---

##  Labels & Types

Every issue must have a **Label** (purpose) and a **Type** (nature).

### Labels
- `epic`          → Release of a certain feature
- `userstory`     → Feature requirement in terms of user story 
- `task`          → Small piece of works  
- `quickfix`      → For small changes & fixes
- `documentation` → For docs-related work  

### Types
- `Feature` → For User Stories  
- `Task`    → For standalone tasks or subtasks  
- `Bug`     → For bug fixes

### Mapping Rules

| Work Item    | Label       | Type      |
|--------------|-------------|-----------|
| Epic         | `epic`      |           |
| User Story   | `userstory` | `Feature` |
| Task/Subtask |             | `Task`    |
| Bug          |             | `Bug`     |

---

##  Priority Levels

Issues must be assigned a **priority**:

| Priority | Meaning                         | Action                               |
|----------|---------------------------------|--------------------------------------|
| `P0`     | Highest priority                | Must be picked up first              |
| `P1`     | Medium priority                 | Address after P0 items               |
| `P2`     | Lowest priority                 | Can be picked up last                |

 **User Stories always require a priority.**

---

##  Board Workflow

We track work using these columns:

1. **To Do**            → Backlog items planned for the sprint  
2. **In Progress**      → User Stories currently being worked on  
3. **In Active**        → Tasks/Subtasks under development  
4. **Testing & Review** → Work under PR & peer/senior review  
5. **Done**             → Completed and approved work  

---

##  Development Process

1. Check the **To Do** column for assigned/available issues.  
2. If no matching issue exists, create a new one with correct **Label, Type, and Priority**.  
3. Move the issue to **In Progress** when starting work.  
4. Break into **Tasks/Subtasks** and move them into **In Active**.  
5. After completion, raise a **Pull Request (PR)** including:  
   - Issue reference number  
   - Full description of changes  
   - Testing/validation notes also documentation
6. Move issue to **Testing & Review**.  
7. Once approved, move to **Done**.  

---

##  Reporting

- We work in **2-week sprints**.  
- Weekly reports include:  
  -  Issues created  
  -  Issues completed  
  -  Pending issues by priority  

---

- Clear hierarchy of work items  
- Consistent labeling and typing  
- Priority-driven development  
- Transparent board tracking  
- Regular reporting for accountability  

---


