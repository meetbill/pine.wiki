## restful_api
将 zabbix api restful 化

zabbix_manager_web 的数据分为3类

> * [X] 通过 API 获取的 zabbix 数据
> * [ ] 存储在 django 数据库中的数据
> * [ ] 存储在 zabbix 的 mysql 中的数据

## 1. 通过 API 获取的 zabbix 数据

通过 API 获取 zabbix 数据的话，不需要创建 django model 以及 djangorest 的序列化