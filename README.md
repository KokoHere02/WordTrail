# WordTrail

英语单词学习应用的后端服务，提供词书与个人词本、学习计划、每日训练、句子翻译练习、学习统计和账号认证等功能。配套前端：[wordtrail-web](https://github.com/KokoHere02/wordtrail-web)。

## 技术栈

- Java 24
- Spring Boot 4.1.0（Spring MVC）
- MyBatis-Flex 1.11.8
- MySQL 8.0.16+
- JJWT 0.12.6、jBCrypt 0.4、Jakarta Validation、Lombok
- Maven 3.9+

## 环境要求

- JDK 24
- Maven 3.9+
- MySQL 8.0.16+

## 快速开始

1. 在 MySQL 中创建空数据库，并导入 `src/main/resources/db/init.sql`（应用不会自动建表）。
2. 配置数据库和签名密钥：

   ```dotenv
   DB_URL=jdbc:mysql://127.0.0.1:3306/word_trail_db?characterEncoding=UTF-8&serverTimezone=Asia/Shanghai
   DB_USERNAME=root
   DB_PASSWORD=root
   JWT_SECRET_BASE64=<至少 32 字节随机数据的 Base64>
   ```

   `JWT_SECRET_BASE64` 必填，可用 `openssl rand -base64 32` 生成。

3. 启动服务：

   ```shell
   mvn spring-boot:run
   ```

   或打包后运行：

   ```shell
   mvn clean package
   java -jar target/WordTrail-1.0.jar
   ```

服务默认监听 `http://localhost:8080`。`init.sql` 内含测试账号 `test / Test123456`（无手机号）。

## 配置

| 环境变量                   | 必需     | 默认值                                        | 说明                                            |
| -------------------------- | -------- | --------------------------------------------- | ----------------------------------------------- |
| `DB_URL`                   | 部署必填 | 本机 `word_trail_db`                          | 数据库连接地址                                  |
| `DB_USERNAME`              | 部署必填 | `root`                                        | 数据库用户名                                    |
| `DB_PASSWORD`              | 部署必填 | `root`                                        | 数据库密码                                      |
| `JWT_SECRET_BASE64`        | 是       | 无                                            | HS256 签名密钥，标准 Base64，解码后至少 32 字节 |
| `SERVER_PORT`              | 否       | `8080`                                        | HTTP 端口                                       |
| `CORS_ALLOWED_ORIGINS`     | 否       | `http://127.0.0.1:5173,http://localhost:5173` | 允许的跨域来源，逗号分隔                        |
| `JWT_ISSUER`               | 否       | `wordtrail`                                   | Token 签发者                                    |
| `JWT_ACCESS_TTL`           | 否       | `30m`                                         | Access Token 有效期                             |
| `REFRESH_TOKEN_TTL`        | 否       | `7d`                                          | Refresh Token 有效期                            |
| `SENTENCE_EDITOR_USER_IDS` | 否       | 空                                            | 可维护句子题库的用户 ID，逗号分隔               |

按需配置的外部服务：

| 环境变量                                                                                      | 说明                              |
| --------------------------------------------------------------------------------------------- | --------------------------------- |
| `PIPER_URL`、`PIPER_US_VOICE`、`PIPER_UK_VOICE`                                               | Piper 发音服务地址及美式/英式音色 |
| `ALIYUN_ACCESS_KEY_ID`、`ALIYUN_ACCESS_KEY_SECRET`、`ALIYUN_SMS_SIGN_NAME`、`SMS_DAILY_LIMIT` | 阿里云短信验证码服务              |
| `MAIL_HOST`、`MAIL_PORT`、`MAIL_USERNAME`、`MAIL_PASSWORD`、`MAIL_DAILY_LIMIT`                | SMTP 邮箱验证码服务               |

Docker 部署另需配置 `.env.example` 中的 `MYSQL_*`、`APP_PORT` 等变量，详见 `.env.example` 与 [Docker 部署](docs/docker.md)。

## 功能

- 账号认证：账号密码、手机验证码、邮箱验证码注册登录，JWT 与 Refresh Token，设备会话管理，改密与找回
- 词书词本：系统词书、个人词本、批量收词与移出、TXT/CSV 导入导出、随机选词
- 单词查询：查词、释义分组、发音、常用短语、易混词、词族
- 学习计划：加入计划、搜索筛选、批量暂停/恢复/移出、到期复习
- 每日训练：认识、默写、听音默写，支持新词/复习配额与错因记录
- 独立专项：限时独立默写、独立跟拼、薄弱词集中巩固
- 句子学习：英译中翻译练习与自评、收藏、句子笔记、题库维护与批量导入
- 学习统计：每日记录、月历、趋势、连续学习天数、个人学习数据导出
- 运维支持：存活/就绪健康检查、数据库结构启动校验

## 项目结构

```text
src/main/java/com/wordtrail
├── book/       词书与个人词本
├── learning/   学习计划、每日训练、默写、跟拼、巩固、统计与发音
├── sentence/   句子题库、翻译练习与笔记
├── word/       单词查询、短语、易混词与词族
├── user/       账号、认证与会话
├── security/   JWT 与认证拦截
├── ops/        健康检查与数据库结构校验
├── common/     统一响应与异常处理
└── config/     Web 与 JSON 配置

src/main/resources
├── application.yml
├── schema-contract.properties
└── db/init.sql
```

## 构建与测试

```shell
mvn clean verify
```

测试默认使用 H2 内存数据库；MySQL 集成测试需配置独立测试库 `WORDTRAIL_MYSQL_TEST_SCHEMA` 与 `DB_URL`，并启用 `mysql-test` profile。