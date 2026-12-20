# 至数云-新一代应用智能平台

[![Docker Pulls](https://img.shields.io/docker/pulls/isxcode/zhishuyun)](https://hub.docker.com/r/isxcode/zhishuyun)
[![build](https://github.com/isxcode/torch-yun/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/isxcode/torch-yun/actions/workflows/build.yml)
[![GitHub Repo stars](https://img.shields.io/github/stars/isxcode/torch-yun)](https://github.com/isxcode/torch-yun)
[![GitHub forks](https://img.shields.io/github/forks/isxcode/torch-yun)](https://github.com/isxcode/torch-yun/fork)
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fisxcode%2Ftorch-yun.svg?type=shield&issueType=license)](https://app.fossa.com/projects/git%2Bgithub.com%2Fisxcode%2Ftorch-yun?ref=badge_shield&issueType=license)
[![GitHub License](https://img.shields.io/github/license/isxcode/torch-yun)](https://github.com/isxcode/torch-yun/blob/main/LICENSE)

<table>
    <tr>
        <td>产品官网</td>
        <td><a href="https://zhishuyun.isxcode.com">https://zhishuyun.isxcode.com</a></td>
    </tr>
    <tr>
        <td>托管平台</td>
        <td><a href="https://zhishuyun-saas.isxcode.com">https://zhishuyun-saas.isxcode.com</a></td>
    </tr>
    <tr>
        <td>GitHub</td>
        <td><a href="https://github.com/isxcode/torch-yun">https://github.com/isxcode/torch-yun</a></td>
    </tr>
    <tr>
        <td>Gitee</td>
        <td><a href="https://gitee.com/isxcode/torch-yun">https://gitee.com/isxcode/torch-yun</a></td>
    </tr>
    <tr>
        <td>友情推荐</td>
        <td><a href="https://zhiqingyun.isxcode.com">[至轻云] - 新一代数据智能平台</a></td>
    </tr>
    <tr>
        <td>关键词</td>
        <td>大模型训练, 智能中心, 模型调用, 模型编排, 人工智能, Pytorch, Docker, HuggingFace</td>
    </tr>
</table>

### 产品介绍

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;至数云是一款企业级、智能化应用平台。一键部署，开箱即用。可智能化实现应用问答、应用搭建、应用部署、应用运维、应用安全、应用集成、应用扩展、应用分析等功能，助力企业构建新一代应用智能平台。


### 功能列表「开源免费」

| 模块     | 功能                                                       |
| :------- | :--------------------------------------------------------- |
| 资源管理 | 计算集群、资源中心                       |
| 智能应用 | AI对话、历史记录、应用列表      |
| 后台管理 | 租户成员、角色管理                                         |
| 平台管理 | 用户中心、租户管理、登录方式、登录日志、行为日志、平台授权 |
| 个人中心 | 基础信息、修改密码、修改手机、修改邮箱、修改语言           |

### 功能列表「企业收费」

| 模块 | 功能 |
| :------- | :------------------------------------------------------------------------------------------------- |
| 至数智能 | 智能对话、历史会话、知识与工具、文件上传、提示词管理、MCP分享 |
| 资源管理 | 应用集群、数据存储、文件管理 |
| 业务规划 | 业务领域、业务术语 |
| 数据定义 | 字段标准、数据标准、脱敏加密 |
| 扩展中心 | 扩展管理 |
| 项目管理 | 项目列表、项目成员、项目资源 |
| 应用管理 | 应用列表、应用模板、发布审批 |
| 应用智能 | 智能接入、知识图谱、工具集成、智能服务 |
| 应用配置 | 基础配置、字典代码、消息通知 |
| 应用设计 | 模型设计、函数设计、组件设计、页面设计、菜单设计、事件设计、流程设计、调度设计 |
| 应用安全 | 身份认证、应用成员、应用组织、应用角色 |
| 应用运维 | 应用监控、登录审计、操作审计、流程审计、调度审计、通知审计、数据平台 |
| 应用服务 | 服务总览、访问策略、开放接口、调用日志 |
| 应用分析 | 数据看板、数据报表 |
| 后台管理 | 租户成员、角色管理、组织架构、通知配置、智能配置、后台设置 |
| 平台管理 | 用户中心、租户管理、免密登录、登录方式、登录日志、行为日志、平台授权、平台设置 |
| 个人中心 | 基础信息、修改密码、修改手机、修改邮箱、安全中心、偏好设置、消息中心 |

### 托管平台

平台地址：https://zhishuyun-saas.isxcode.com </br>
账号注册：登录方式 > 短信登录 「添加咨询微信，申请审批」</br>
咨询微信：fanZqyccc

### 快速部署

```bash
# 访问地址：http://localhost:8080
# 管理员账号：admin 
# 管理员密码：admin123
docker run -p 8080:8080 -d isxcode/zhishuyun
```

### 源码构建

- Mac或Linux「terminal中执行」

```bash
# 安装包路径: /tmp/torch-yun/torch-yun-dist/build/distributions/zhishuyun.tar.gz
cd /tmp
git clone https://github.com/isxcode/torch-yun.git
docker run --rm \
  -v /tmp/torch-yun:/torch-yun \
  -it isxcode/zhishuyun-build \
  gradle package
```

- Windows「CMD中执行」

```bash
# 安装包路径: C:\Users\isxcode\Downloads\torch-yun\torch-yun-dist\build\distributions\zhishuyun.tar.gz
cd Downloads
git clone https://github.com/isxcode/torch-yun.git
docker run --rm ^
  -v C:\Users\isxcode\Downloads\torch-yun:/torch-yun ^
  -it isxcode/zhishuyun-build ^
  gradle package
```

### 相关文档

- [快速体验](https://zhishuyun.isxcode.com/zh/docs/1/0)
- [产品手册](https://zhishuyun.isxcode.com/zh/docs/2/0)
- [开发手册](https://zhishuyun.isxcode.com/zh/docs/2/1)
- [博客](https://ispong.isxcode.com/tags/)

### 产品展示

<table>
    <tr>
        <td><img src="https://zhishuyun-saas.isxcode.com/tools/open/file/web-product-5.png" alt="登录页" width="400"/></td>
        <td><img src="https://zhishuyun-saas.isxcode.com/tools/open/file/web-product-6.png" alt="首页" width="400"/></td>
    </tr>
    <tr>
        <td><img src="https://zhishuyun-saas.isxcode.com/tools/open/file/web-product-7.png" alt="数据源" width="400"/></td>
        <td><img src="https://zhishuyun-saas.isxcode.com/tools/open/file/web-product-8.png" alt="作业流" width="400"/></td>
    </tr>
    <tr>
        <td><img src="https://zhishuyun-saas.isxcode.com/tools/open/file/web-product-9.png" alt="pySpark" width="400"/></td>
        <td><img src="https://zhishuyun-saas.isxcode.com/tools/open/file/web-product-10.png" alt="运行结果" width="400"/></td>
    </tr>
    <tr>
        <td><img src="https://zhishuyun-saas.isxcode.com/tools/open/file/web-product-11.png" alt="作业配置" width="400"/></td>
        <td><img src="https://zhishuyun-saas.isxcode.com/tools/open/file/web-product-12.png" alt="任务调度" width="400"/></td>
    </tr>
    <tr>
        <td><img src="https://zhishuyun-saas.isxcode.com/tools/open/file/web-product-13.png" alt="数据分层" width="400"/></td>
        <td><img src="https://zhishuyun-saas.isxcode.com/tools/open/file/web-product-14.png" alt="数据地图" width="400"/></td>
    </tr>
</table>
