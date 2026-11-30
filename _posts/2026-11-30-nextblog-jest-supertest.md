---
layout: post
title: NextBlog 测试实战：用 Jest、Supertest 和 PostgreSQL 验证注册与权限
date: 2026-11-30 00:00:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/接口文档与测试
description: NextBlog 测试实战：用 Jest、Supertest 和 PostgreSQL 验证注册与权限，结合NextBlog的真实Session、CSRF、邮箱注册与PostgreSQL代码。
keywords: Swagger, OpenAPI, Jest, Supertest, Express, TypeScript, TypeORM
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

## 1. 先说明项目现状和本文目标

NextBlog当前`pnpm test:api`使用Node内置`node:test`和Supertest，不是Jest。本文提供独立Jest学习示例，覆盖同一个Express应用与真实PostgreSQL，保留现有测试，不把更换测试运行器误写成已完成的生产重构。

下载[完整示例包](/assets/downloads/nextblog-api-quality/examples.zip)，内含tsconfig.json、jest.config.cjs、registration.test.cjs和OpenAPI文件。将三个测试相关文件放到NextBlog根目录下的`docs/api-lessons/`。示例依赖本项目server源码，不能脱离项目当成独立服务运行。

## 2. Jest、Supertest、断言、数据库各负责什么

Jest负责发现test、执行生命周期钩子、提供expect与mock、汇总结果；Supertest向Express app发HTTP请求并支持Cookie agent；TypeORM/pg连接测试数据库。它们不自动替你决定权限正确与否，期望值需要我们根据业务写出。

测试边界分三层：纯函数单元测试验证一小段规则；当前示例是接口集成测试，走Session、CSRF、Zod、数据库和事务；浏览器端到端测试才会点击按钮、触发onSubmit并验证页面。Supertest返回201不证明确认密码输入框在手机上可见。

[Jest官方入门](https://jestjs.io/docs/getting-started)介绍test/expect与安装；本文选择Jest 30系列，实际验证版本在下载包记录中。不要混用`import { test } from 'node:test'`和Jest运行器。

## 3. 为什么先把TypeScript编译为JS

原后端是.ts，Jest不能仅因为安装了TypeScript就自动理解全部TS语法。可选择转译器，或者先tsc。这里选择先tsc：减少ts-jest/Jest版本配对问题，也把“编译失败”与“业务断言失败”分开。

测试本身使用.cjs，以便初学者专注Jest API。测试的是TypeScript后端编译后的真实代码，不是另写一个假的Express应用。

{% raw %}
```powershell
pnpm add -D jest@30
pnpm exec tsc -p docs/api-lessons/tsconfig.json
$env:TEST_DATABASE_URL='postgresql://test_user:replace-password@localhost:5432/postgres'
pnpm exec jest --config docs/api-lessons/jest.config.cjs --runInBand
```
{% endraw %}

账号需能创建临时数据库，仅使用你自己的测试PostgreSQL。真实密码通过本机环境变量设置，不提交到仓库。示例不会使用连接串指定库做truncate或drop，而是创建随机名字的新库；不要删掉这个隔离步骤后拿业务库试验。

将`docs/api-lessons/build/`加入.gitignore。现有根node_modules已包含pg、supertest、typeorm等依赖；不要在server里重复初始化package.json。

## 4. 两份配置逐项阅读

{% raw %}
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "CommonJS",
    "moduleResolution": "Node",
    "esModuleInterop": true,
    "strict": true,
    "skipLibCheck": true,
    "rootDir": "../..",
    "outDir": "build",
    "types": [
      "node"
    ]
  },
  "include": [
    "../../server/app.ts",
    "../../server/db.ts"
  ]
}
```
{% endraw %}

rootDir指向项目根，是编译源码的公共根；outDir是本示例下build，最终生成build/server/app.js等。include只列app/db入口，TypeScript会沿import带入实体、迁移、注册与邮件类型。CommonJS对应测试中的require；esModuleInterop适配Express/Supertest等导入形式；strict继续做类型检查。

{% raw %}
```js
module.exports = { rootDir: __dirname, testEnvironment: 'node', testMatch: ['<rootDir>/registration.test.cjs'], transform: {}, testTimeout: 30000, maxWorkers: 1 };
```
{% endraw %}

rootDir=__dirname让路径基于配置所在目录，而不是随终端位置变化。testEnvironment=node表示不模拟DOM；testMatch只挑本文的.cjs，避免Jest误读已有node:test文件；transform={}因为已提前编译；testTimeout给数据库初始化合理时间；maxWorkers=1与--runInBand在教学环境串行执行，便于观察和控制连接数。

以后改了server源码，必须重新tsc，否则测试可能验证旧build。可以给package.json新增自己的`test:jest`串联两条命令，但不要悄悄覆盖现有test:api。

## 5. beforeAll：一步步建立真实测试环境

beforeAll在本文件测试前执行一次：检查TEST_DATABASE_URL；复制URL并连接postgres管理库；用randomBytes产生限定格式的库名；CREATE DATABASE后记录created=true；将业务URL指向新库；initialize TypeORM并runMigrations；用createApp注入新库的pg Pool、随机Session密钥和测试mailer。

两个池都必须指向新库：TypeORM保存用户与验证码，connect-pg-simple保存Session。漏传pool会使Session落到默认DATABASE_URL，破坏隔离。导入app而不是index，避免监听4000、注册退出信号和启动真实服务。

数据库还没初始化完就开始test会随机报表不存在，所以钩子必须async并await。[Jest生命周期文档](https://jestjs.io/docs/setup-teardown)说明beforeAll/afterAll与每例前后钩子的区别。

## 6. jest.fn测试邮件发送，不把验证码暴露给浏览器

mailer=jest.fn(async(email,code)=>codes.set(email,code))记录每次调用并把验证码放进测试内存。生产仍用真实SMTP函数；测试不会向example.com发邮件，也没有给API添加“查询验证码”的后门。

`toHaveBeenCalledWith(email, expect.stringMatching(/^\d{6}$/))`检查正确收件人与6位数字；`not.toHaveBeenCalled()`检查CSRF拦截发生在发邮件之前。beforeEach用mockClear清调用记录，保留实现。若用mockReset，会连实现一起清掉，后续注册取不到验证码；两者不能混用。

数据库不在每个测试前清空，因此用不同邮箱让测试互相独立，不能依赖“上一个test正好注册了某人”。示例都重新创建agent；本文件请求量低于共享IP限流，若扩展大量用例应考虑限流隔离，而不是遇到429就无条件放开生产限制。

## 7. browser()、post()、registration()三个辅助方法

browser不是启动真实浏览器，而是创建Supertest agent并GET/auth/session，返回agent和csrf。agent保存Set-Cookie，后续请求才能对应同一个Session；request(app)每次新建请求不能自动替你维持这段状态。

post统一拼/api并添加Origin和CSRF，减少每例重复。HTTP客户端测试可显式设置Origin；真实网页则由浏览器生成。registration组装六个注册字段，确认密码与密码相同，验证码由测试mailer获取。

这三个方法不能把所有断言也藏进去，否则test本体看不出业务行为。辅助函数负责准备，断言仍留在具体测试里。

## 8. 四个test分别证明什么

第一例缺CSRF，期望403且没有邮件调用。这是安全失败路径，不能只测试正常注册。

第二例先发码，检查API响应不泄露verificationCode，mock收到正确邮箱与格式；把确认密码改成不同值，期望400；再查询users确认没有创建账号。仅检查400不足以证明数据库没有被错误写入。

第三例完成注册，检查role=user、无passwordHash、Cookie含HttpOnly、新csrf不同；用新csrf重放同一验证码，应400；普通用户发文章应403；退出应204，重新GET/session看到user=null；使用原密码再登录应200。把必须连续发生的状态转换放在同一个test内，而不是让多个test依赖执行顺序。

第四例短时间重复发码，第二次429且mailer仅调用一次。它证明冷却不是单纯的前端按钮禁用。过期、5次错误、并发消费等更完整边界已在原server/registration.test.ts覆盖，可按同样思路迁移，本文没有声称4例替代全部既有测试。

## 9. 完整测试源码

{% raw %}
```js
const { randomBytes } = require('node:crypto');
const { Client, Pool } = require('pg');
const request = require('supertest');
const { createDatabase } = require('./build/server/db.js');
const { createApp } = require('./build/server/app.js');

const origin = 'http://localhost:3000';
const codes = new Map();
const mailer = jest.fn(async (email, code) => { codes.set(email, code); });
let controller, db, service, database, created = false;
beforeAll(async () => {
  if (!process.env.TEST_DATABASE_URL) throw new Error('Set TEST_DATABASE_URL to a test PostgreSQL connection with CREATEDB permission');
  const target = new URL(process.env.TEST_DATABASE_URL);
  const admin = new URL(target); admin.pathname = '/postgres';
  controller = new Client({ connectionString: admin.toString() });
  await controller.connect();
  database = 'nextblog_jest_' + randomBytes(6).toString('hex');
  await controller.query(`CREATE DATABASE "${database}"`); created = true;
  target.pathname = '/' + database;
  db = await createDatabase(target.toString()).initialize();
  await db.runMigrations();
  service = createApp(db, { origin, secret: randomBytes(48).toString('hex'), mailer,
    pool: new Pool({ connectionString: target.toString() }) });
});
beforeEach(() => { mailer.mockClear(); });
afterAll(async () => {
  try { if (service) await service.close(); }
  finally {
    try { if (db?.isInitialized) await db.destroy(); }
    finally {
      if (controller) {
        try {
          // The only drop target is a fresh, internally generated test database.
          if (created && /^nextblog_jest_[a-f0-9]{12}$/.test(database))
            await controller.query(`DROP DATABASE "${database}"`);
        } finally { await controller.end(); }
      }
    }
  }
});
async function browser() {
  const agent = request.agent(service.app);
  const r = await agent.get('/api/auth/session').expect(200);
  return { agent, csrf: r.body.csrf };
}
function post(client, path, body) {
  return client.agent.post('/api' + path).set('Origin', origin)
    .set('X-CSRF-Token', client.csrf).send(body);
}
function registration(email, code) {
  return { email, username: 'Jest读者', password: 'Testing-password-123',
    confirmPassword: 'Testing-password-123', verificationCode: code };
}
test('没有CSRF时拒绝发送验证码，也不发送邮件', async () => {
  await request(service.app).post('/api/auth/register/code')
    .set('Origin', origin).send({ email: 'csrf@example.com' }).expect(403);
  expect(mailer).not.toHaveBeenCalled();
});
test('两次密码不一致时拒绝；验证码不通过接口返回', async () => {
  const client = await browser(); const email = 'mismatch@example.com';
  const sent = await post(client, '/auth/register/code', { email }).expect(200);
  expect(sent.body).not.toHaveProperty('verificationCode');
  expect(mailer).toHaveBeenCalledWith(email, expect.stringMatching(/^\d{6}$/));
  const body = registration(email, codes.get(email));
  await post(client, '/auth/register', { ...body, confirmPassword: 'another-password' }).expect(400);
  expect((await db.query('SELECT id FROM users WHERE email=$1', [email]))).toHaveLength(0);
});
test('注册自动登录、禁止重放与越权，退出后可重新登录', async () => {
  const client = await browser(); const email = 'reader@example.com';
  await post(client, '/auth/register/code', { email }).expect(200);
  const body = registration(email, codes.get(email));
  const r = await post(client, '/auth/register', body).expect(201);
  expect(r.body.user).toMatchObject({ email, role: 'user' });
  expect(r.body.user).not.toHaveProperty('passwordHash');
  expect(r.headers['set-cookie'].join(';')).toMatch(/HttpOnly/);
  expect(r.body.csrf).not.toBe(client.csrf); client.csrf = r.body.csrf;
  await post(client, '/auth/register', body).expect(400);
  await post(client, '/articles', {title:'测试',slug:'test',excerpt:'',category:'测试',content:'正文'}).expect(403);
  await post(client, '/auth/logout').expect(204);
  const anonymous = await client.agent.get('/api/auth/session').expect(200);
  expect(anonymous.body.user).toBeNull(); client.csrf = anonymous.body.csrf;
  await post(client, '/auth/login', {email,password:body.password}).expect(200);
});
test('验证码重发冷却由后端控制', async () => {
  const client = await browser(); const email = 'cooldown@example.com';
  await post(client, '/auth/register/code', {email}).expect(200);
  await post(client, '/auth/register/code', {email}).expect(429);
  expect(mailer).toHaveBeenCalledTimes(1);
});
```
{% endraw %}

## 10. afterAll为什么不能省

service.close关闭Session Store定时器与pg Pool，db.destroy关闭TypeORM池，之后才删除测试库并结束管理连接。否则可能遇到“数据库仍有连接”或Jest结束后不退出。

created标记加库名正则限制DROP对象，确保清理只针对自己刚创建的随机测试库。嵌套finally让前一步出错也尽量释放后一资源；若清理失败应暴露错误排查，不要用--forceExit掩盖泄漏。

beforeAll失败时afterAll仍可能执行，因此db/service都先检查是否存在。若连接初始化异常导致资源状态不明，应检查服务端活动连接，不要直接对现有业务库执行强制删除。

## 11. 异步断言和常见误区

每个Supertest请求都await或return。漏await时测试函数可能先结束，失败变成未处理拒绝或假成功。`expect(object).toEqual(...)`比较结构，toBe比较引用/原始值；toMatchObject只检查关心字段，适合含随机UUID和时间戳的响应。

想检查Promise拒绝时用`await expect(promise).rejects...`；不要给同一个async test同时传done。验证码时间测试优先注入now函数，直接开启全局fake timers可能影响Session、数据库连接和网络超时，导致意外挂起。

报403先看Origin/CSRF；报401看agent是否保存Cookie；注册成功后突然403看是否更新csrf；relation不存在看迁移；Jest无法解析import看是否编译/路径正确；测试不退出看连接和定时器。不要一律归因于Jest不支持Express。

## 12. 覆盖率与持续集成怎么增加

可运行`pnpm exec jest --config docs/api-lessons/jest.config.cjs --runInBand --coverage --collectCoverageFrom='build/server/**/*.js'`观察编译后JS覆盖率；若需要映射回TS，在tsconfig打开sourceMap并确认报告映射正确。覆盖率数字不能替代权限、并发、过期等业务断言。

CI为测试提供独立PostgreSQL服务和测试环境变量，依次安装锁定依赖、tsc、Jest。dink的CI只构建静态文章，不运行你的NextBlog数据库测试。Swagger校验与Jest断言可以分别放CI步骤：前者验证文档结构，后者验证应用行为。

本次验证记录见下方。回顾源码与事件可看[详细教程总导航]({% post_url 2026-11-24-nextblog-zero-00-guide %})。


## 本次验证记录（2026-11-30）

已先用项目TypeScript编译真实后端，再用 Jest 30.5.2 运行本文完整示例：1个测试套件、4个测试全部通过。使用独立随机PostgreSQL数据库，测试结束后清理；未发送真实邮件。当前项目原有node:test脚本保持不变。
