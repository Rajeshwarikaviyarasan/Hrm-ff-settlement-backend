# HRM Suite — Node.js Backend

## Setup

```bash
npm install
# Edit .env with your MySQL credentials
node config/migrate.js   # create tables + seed data
npm run dev              # start server (port 5000)
```

## Default Users

| Role     | Username | Password  |
|----------|----------|-----------|
| Admin    | admin    | Admin@123 |
| HR       | hr       | Hr@123    |
| Manager  | manager  | Mgr@123   |
| Employee | employee | Emp@123   |

## Auth

```
POST /api/auth/login     { username, password }  → { token, user }
GET  /api/auth/me        Bearer <token>           → { id, username, role }
```

## Module Endpoints

All endpoints: `GET /api/:module` · `GET /api/:module/:id` · `POST /api/:module` · `PUT /api/:module/:id` · `DELETE /api/:module/:id`

Query params on GET list: `?page=1&limit=20&search=keyword`

| Module Path     | Table                  | Read          | Write         | Delete  |
|-----------------|------------------------|---------------|---------------|---------|
| core-hr         | core_hr_employees      | all           | admin, hr     | admin, hr |
| recruitment     | recruitment_candidates | admin,hr,mgr  | admin, hr     | admin   |
| attendance      | time_attendance        | all           | admin,hr,mgr  | admin, hr |
| leaves          | leave_requests         | all           | all           | admin,hr,mgr |
| payroll         | payroll                | admin, hr     | admin         | admin   |
| performance     | performance_goals      | all           | admin,hr,mgr  | admin, hr |
| learning        | learning_courses       | all           | admin,hr,mgr  | admin, hr |
| ess             | ess_requests           | all           | all           | admin, hr |
| assets          | assets                 | admin,hr,mgr  | admin, hr     | admin, hr |
| engagement      | engagement_surveys     | all           | admin, hr     | admin   |
| compliance      | compliance_documents   | admin, hr     | admin, hr     | admin   |
| exit            | exit_separation        | admin,hr,mgr  | admin, hr     | admin   |
| reports         | reports                | admin,hr,mgr  | admin, hr     | admin   |
| ai-features     | ai_features            | admin,hr,mgr  | admin         | admin   |

## Field Reference

### core-hr
`employee`, `department`, `designation`, `manager`, `status`

### recruitment
`candidate`, `role`, `stage`, `interviewer`, `date`

### attendance
`employee`, `date`, `check_in`, `check_out`, `hours`, `status`

### leaves
`employee`, `leave_type`, `from_date`, `to_date`, `days`, `status`

### payroll
`employee`, `month`, `basic`, `allowances`, `deductions`, `net_pay`, `status`

### performance
`employee`, `goal`, `target`, `progress`, `rating`

### learning
`employee`, `course`, `category`, `progress`, `completion`

### ess
`request_type`, `employee`, `submitted_date`, `status`, `resolved_date`

### assets
`asset_name`, `type`, `assigned_to`, `date`, `condition`

### engagement
`survey`, `audience`, `responses`, `score`, `survey_date`

### compliance
`document`, `category`, `version`, `last_updated`, `status`

### exit
`employee`, `last_day`, `notice_period`, `ff_status`, `exit_score`

### reports
`report_name`, `type`, `period`, `generated`, `format`

### ai-features
`feature`, `status`, `accuracy`, `users`, `last_run`
"# Hrm-ff-settlement-frontend" 
"# Hrm-ff-settlement-frontend" 
