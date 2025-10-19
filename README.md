Project Overview:
This project analyzes employee participation across projects, project progress (upcoming vs. completed), departmental workload, and budget distribution. 
The goal is to provide management with a clear picture of performance, budget management, resource allocation, and insights for better decision-making.

Key objectives:  
- Track employee involvement across different projects  
- Monitor project progress (upcoming vs. completed)  
- Analyze departmental workload and goals  
- Visualize project and departmental budget allocation
The results are visualized using Power BI dashboards, making insights accessible and actionable for management.

Technologies Used:
- SQL Server - data querying and preparation
- Power BI - interactive visualizations and dashboards
- GitHub - repository management and version control

SQL Queries:
1. Create Project Status Table (CTE):
WITH project_status AS (
    SELECT 
        project_id,
        project_name,
        project_budget,
        'upcoming' AS status
    FROM upcoming_projects
    UNION ALL
    SELECT 
        project_id,
        project_name,
        project_budget,
        'completed' AS status
    FROM completed_projects
)
2. Retrieve Employee & Project Details:
SELECT 
    e.employee_id,
    e.first_name,
    e.last_name,
    e.job_title,
    e.salary,
    d.Department_Name,
    d.Department_Budget,
    d.Department_Goals,
    pa.project_id,
    ps.project_name,
    ps.project_budget,
    ps.status
FROM employees e
JOIN departments d ON e.department_id = d.Department_ID
JOIN project_assignments pa ON e.employee_id = pa.employee_id
JOIN project_status ps ON ps.project_id = pa.project_id;

Power BI Dashboard:
The SQL data is imported into Power BI for visualization. The dashboard includes:  
- Employee participation per project  
- Project progress (upcoming vs completed)  
- Departmental workload and goal tracking  
- Project and department budget allocation

Screenshot:

![Power BI Dashboard](Project_Overview_Screenshot.png)
