
## 查看日志
http://myadmin.cc/supervisor


### 创建模块
php artisan module:make Admin

## 常用命令

### 创建模块
php artisan module:make User

### 创建控制器

#### 生成普通控制器
php artisan module:make-controller UserController User

#### 生成资源控制器
php artisan module:make-controller PostController User --resource

#### 生成 API 控制器
php artisan module:make-controller Api/PostController User --api


### 创建模型

#### 生成模型
php artisan module:make-model Post User

#### 生成模型和迁移
php artisan module:make-model Post User -m

#### 生成模型、迁移和控制器
php artisan module:make-model Post User -mc
php artisan module:make-model Ad Admin -mc
php artisan module:make-model AdSort Admin -mc
php artisan module:make-model Article Admin -mc
php artisan module:make-model Article_0 Admin -m
php artisan module:make-model Article_1 Admin -m
php artisan module:make-model Article_2 Admin -m
php artisan module:make-model Article_3 Admin -m
php artisan module:make-model Article_4 Admin -m
php artisan module:make-model Article_5 Admin -m
php artisan module:make-model Article_6 Admin -m
php artisan module:make-model Article_7 Admin -m
php artisan module:make-model Article_8 Admin -m
php artisan module:make-model Article_9 Admin -m
php artisan module:make-model city Admin -mc
php artisan module:make-model Config Admin -mc
php artisan module:make-model config_data Admin -mc
php artisan module:make-model dept Admin -mc
php artisan module:make-model dict Admin -mc
php artisan module:make-model dict_data Admin -mc
php artisan module:make-model example Admin -mc
php artisan module:make-model example2 Admin -mc
php artisan module:make-model item Admin -mc
php artisan module:make-model item_cate Admin -mc
php artisan module:make-model level Admin -mc
php artisan module:make-model link Admin -mc
php artisan module:make-model member Admin -mc
php artisan module:make-model member_level Admin -mc
php artisan module:make-model menu Admin -mc
php artisan module:make-model notice Admin -mc
php artisan module:make-model position Admin -mc
php artisan module:make-model role Admin -mc
php artisan module:make-model role_menu Admin -mc
php artisan module:make-model user Admin -mc
php artisan module:make-model user_role Admin -mc

### 创建迁移
#### 生成迁移
php artisan module:make-migration create_posts_table User
php artisan module:make-migration create_posts_table User

#### 生成迁移（指定表名）
php artisan module:make-migration create_posts_table Blog --create=posts


#### 运行所有模块迁移
php artisan module:migrate

#### 运行指定模块迁移
php artisan module:migrate Blog

#### 回滚模块迁移
php artisan module:migrate-rollback Blog

#### 重置模块迁移
php artisan module:migrate-reset Blog

#### 刷新模块迁移
php artisan module:migrate-refresh Blog




### 中间件
php artisan module:make-middleware AuthMiddleware Blog

### 请求验证
php artisan module:make-request CreatePostRequest Blog

### 服务提供者
php artisan module:make-provider CustomServiceProvider Blog

### 启用模块
php artisan module:enable User

### 禁用模块
php artisan module:disable User

### 列出所有模块
php artisan module:list


## 发布模块资源
#### 发布所有模块资源
php artisan module:publish

#### 发布指定模块资源
php artisan module:publish Blog


#### 发布模块配置
php artisan module:publish-config Blog

#### 发布模块迁移
php artisan module:publish-migration Blog

#### 发布模块翻译文件
php artisan module:publish-translation Blog


### 运行 Seeder
#### 运行所有模块 seeder
php artisan module:seed

#### 运行指定模块 seeder
php artisan module:seed Blog

#### 运行指定 seeder 类
php artisan module:seed Blog --class=PostsTableSeeder



### 其他命令
#### 生成 Seeder
php artisan module:make-seeder PostsTableSeeder Blog

#### 生成 Factory
php artisan module:make-factory PostFactory Blog

#### 生成 Job
php artisan module:make-job ProcessPost Blog

#### 生成 Event
php artisan module:make-event PostCreated Blog

#### 生成 Listener
php artisan module:make-listener SendNotification Blog

#### 生成 Mail
php artisan module:make-mail PostNotification Blog

#### 生成 Notification
php artisan module:make-notification PostPublished Blog

#### 生成 Policy
php artisan module:make-policy PostPolicy Blog

#### 生成 Rule
php artisan module:make-rule UniqueTitle Blog

#### 生成 Resource
php artisan module:make-resource PostResource Blog

#### 生成 Test
php artisan module:make-test PostTest Blog





## 生产环境注意事项

### 生产环境优化：
```php
composer dump-autoload --optimize

# 缓存模块
php artisan module:cache

# 清除模块缓存
php artisan module:cache-clear

# 优化自动加载
composer dump-autoload --optimize

# 缓存配置
php artisan config:cache

# 缓存路由
php artisan route:cache

# 缓存视图
php artisan view:cache

```



### 配置缓存：
``` 
php artisan config:cache
php artisan route:cache  # 注意：闭包路由不能缓存，模块路由通常是文件，可缓存

```

### 模块开关：
    通过 module.json 或环境变量动态控制模块启用。 
 
