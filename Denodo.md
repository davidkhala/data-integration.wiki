[web](https://www.denodo.com/)

A thick client for desktop
- similar to Oracle Data Integrator

current version: 9.3

<img alt="gartner: data integration 2024" src="https://github.com/user-attachments/assets/13bf15da-e4bc-45af-9abb-24ab737ca67f" />
https://www.denodo.com/en/document/analyst-report/gartner-magic-quadrant-data-integration-tools-2024

## Database Adaptor
Denodo 用于连接外部数据源
- 即使是连接内部的 metadata database，Denodo 也通过一个 adapter 来访问它

## module: Scheduler
The Scheduler module is a complementary tool that allows scheduling batch tasks using any of the former modules to automatically extract and filter data from several sources and export them to the desired format
- disk size: 596MB
## module: Virtual DataPort
The Virtual DataPort module provides **real-time** integration of any relevant information for the company, whatever its origin, format, and structure level.
- disk size: 2.71 GB

Virtual DataPort Administration Tool
- default credential
  - user: `admin`
  - password: `admin`
- metadata database configuration
  - 

Metadata database
- default to *Embedded Derby Server* (Apache Derby)
- in case change in metadata database configuration, Denodo 不会自动帮你迁移原有 metadata 数据库中的内容到新的数据库。
- suggest to use external db for production
  - drawback：会导致不能使用 Solution Manager 的无停机发布功能

## Data Marketplace
[Docs](https://community.denodo.com/docs/html/browse/latest/en/vdp/data_catalog/introducing_the_data_catalog/introducing_the_data_catalog)

# Community
Tech partner
- [Denodo and BI Tools](https://community.denodo.com/kb/en/view/document/Denodo%20and%20BI%20Tools)
- [Denodo Governance Bridge for Collibra](https://community.denodo.com/docs/html/document/denodoconnects/latest/en/Denodo%20Governance%20Bridge%20for%20Collibra%20-%20User%20Manual)

## Denodo Express
the community edition
- [download](https://community.denodo.com/express/download)

## [Denodo Harbor Registry](https://harbor.open.denodo.com/harbor/projects)
The public container registry
- TODO: user guide
