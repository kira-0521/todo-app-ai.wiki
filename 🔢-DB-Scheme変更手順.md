## 🏃‍♂️ 手順

1. `pscale connect {db-name} {branch-name} --port 3309`
2. envファイル：`DATABASE_URL = 'mysql://root@{IP}/{db-name}'`
3. `npx prisma db push`
4. `pscale shell todo-app-ai {branch}` でテーブル確認
5. [Create a deploy request](https://planetscale.com/docs/prisma/prisma-quickstart#create-a-deploy-request)

【参考】
https://github.com/kira-0521/todo-app-ai/issues/29