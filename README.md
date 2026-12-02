# GenLab Group CI/CD 基建中心

本仓库是 `genlab-group` 的核心基础设施仓库，用于集中维护组织级别的 GitHub Actions 可复用工作流（Reusable Workflows）和默认配置。

##  核心工作流

### 1. Cloudflare Workers 自动化部署 (`deploy-cloudflare.yml`)

该工作流用于将项目自动构建并部署到 Cloudflare Workers 平台。

**前置条件：**
组织管理员已在 GitHub Organization Secrets 中配置以下凭证：
- `CLOUDFLARE_ACCOUNT_ID`
- `CLOUDFLARE_API_TOKEN`