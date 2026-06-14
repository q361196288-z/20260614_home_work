### 1.继承redisSpider之后的start_request和原始scrapy的start_request有什么区别
````
1.直观区别
````    
    原始scrapy:
        ✅ 爬虫启动时立即执行
        ✅ 只执行一次
        ✅ 从 start_urls 列表生成初始请求
        ✅ 请求直接发送到调度器（内存队列）
        ❌ 不支持分布式，每个爬虫实例都会执行
    -redisSpider:
        延迟执行，等待 Redis 中有 URL
        通过 redis_key获取Redis里的url列表
        可能被多次调用（持续监听）
        支持多实例共享 URL
````
2.核心区别对比
````
| 特性 | Scrapy Spider | RedisSpider |
|------|---------------|-------------|
| **触发时机** | 爬虫启动后立即执行 | 延迟执行，等待 Redis 中有 URL |
| **URL 来源** | `start_urls` 类属性 | Redis 列表（通过 `redis_key`） |
| **执行次数** | 只执行一次 | 可能被多次调用（持续监听） |
| **分布式支持** | ❌ 不支持 | ✅ 支持多实例共享 URL |
| **阻塞机制** | 不阻塞 | 阻塞等待 Redis 数据 |
| **爬虫生命周期** | 处理完所有请求后结束 | 队列为空也不结束，持续等待新 URL |
| **URL 管理方式** | 静态配置 | 动态推送 |
````
3.工作原理差异
````
- 原始 Scrapy:
   - 爬虫启动 → 立即执行 start_requests → 从 start_urls 生成请求 → 发送到内存队列 → 处理完毕结束
- RedisSpider:
   - 爬虫启动 → 检查 Redis 中的 redis_key → 
   - ├─ 有URL → 生成Request并处理 
   - └─ 为空 → 阻塞等待（不会结束爬虫） 
   - → 持续监听新的URL推送
````
4.使用方式对比
````
- 传统 Scrapy:
  - 启动方式
    - scrapy crawl myspider
  - URL 硬编码在代码中
    - start_urls = ['http://example.com/page1']
- RedisSpider:
   - 启动方式
     - scrapy crawl my_redis_spider
     - 爬虫启动后处于等待状态...
   - 在另一个终端向 Redis 推送 URL
     - 使用命令行
       - redis-cli lpush myspider:start_urls http://example.com/page1 
     - 使用 Python 
       - import redis r = redis.Redis() 
       - r.lpush('myspider:start_urls', 'http://example.com/page1')

### 2. RedisSpider 发送 GET 请求

#### 1. 基本用法

```python
from scrapy_redis.spiders import RedisSpider
import scrapy


class MyRedisSpider(RedisSpider):
    name = 'my_redis_spider'
    redis_key = 'my_redis_spider:start_urls'
    
    def parse(self, response):
        # 处理响应
        title = response.css('title::text').get()
        yield {
            'url': response.url,
            'title': title
        }
```

**工作流程：**
```
1. 启动爬虫: scrapy crawl my_redis_spider
2. 推送URL到Redis: redis-cli lpush my_redis_spider:start_urls https://example.com
3. RedisSpider自动从Redis获取URL并发送GET请求
4. 响应返回后调用parse方法处理
```

---

#### 2. 自定义请求参数

如果需要添加请求头、Cookies等参数，需要重写 `make_requests_from_url` 方法：

```python
from scrapy_redis.spiders import RedisSpider
import scrapy


class MyRedisSpider(RedisSpider):
    name = 'my_redis_spider'
    redis_key = 'my_redis_spider:start_urls'
    
    custom_settings = {
        'DEFAULT_REQUEST_HEADERS': {
            'Accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8',
            'Accept-Language': 'zh-CN,zh;q=0.9,en;q=0.8',
        }
    }
    
    def make_requests_from_url(self, url):
        """
        从Redis获取URL后，自定义请求参数
        """
        return scrapy.Request(
            url=url,
            callback=self.parse,
            headers={
                'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
                'Referer': 'https://www.google.com',
            },
            cookies={'session_id': 'abc123'},
            meta={'dont_redirect': True},  # 禁止重定向
            dont_filter=True  # 不去重
        )
    
    def parse(self, response):
        yield {
            'url': response.url,
            'status': response.status
        }
```

---

#### 3. 携带参数的 GET 请求

##### 方式一：直接在 URL 中添加参数

```python
# 推送带参数的URL到Redis
redis-cli lpush my_redis_spider:start_urls "https://api.example.com/data?page=1&size=10"
redis-cli lpush my_redis_spider:start_urls "https://api.example.com/data?page=2&size=10"
```

##### 方式二：在回调中动态生成

```python
from scrapy_redis.spiders import RedisSpider
import scrapy
from urllib.parse import urlencode


class MyRedisSpider(RedisSpider):
    name = 'my_redis_spider'
    redis_key = 'my_redis_spider:start_urls'
    
    def parse(self, response):
        # 解析当前页面
        data = response.json()
        yield data
        
        # 动态生成下一页请求
        if data.get('has_next'):
            next_page = data['current_page'] + 1
            params = {
                'page': next_page,
                'size': 10,
                'keyword': 'python'
            }
            base_url = 'https://api.example.com/data'
            full_url = f"{base_url}?{urlencode(params)}"
            
            yield scrapy.Request(
                url=full_url,
                callback=self.parse,
                dont_filter=False  # 启用去重
            )
```

---

#### 4. 批量推送 GET 请求

```python
import redis
import json


def push_urls_to_redis():
    """批量推送URL到Redis"""
    r = redis.Redis(host='localhost', port=6379, db=0)
    
    # 单个URL
    r.lpush('my_redis_spider:start_urls', 'https://example.com/page1')
    
    # 批量URL
    urls = [
        'https://example.com/page1',
        'https://example.com/page2',
        'https://example.com/page3',
    ]
    r.lpush('my_redis_spider:start_urls', *urls)
    
    # 从文件读取URL
    with open('urls.txt', 'r') as f:
        urls = [line.strip() for line in f if line.strip()]
        r.lpush('my_redis_spider:start_urls', *urls)
    
    print(f"已推送 {len(urls)} 个URL到Redis")


if __name__ == '__main__':
    push_urls_to_redis()
```

---

#### 5. 完整的实战示例

```python
from scrapy_redis.spiders import RedisSpider
import scrapy


class DoubanRedisSpider(RedisSpider):
    """豆瓣电影分布式爬虫"""
    name = 'douban_redis'
    redis_key = 'douban_redis:start_urls'
    
    custom_settings = {
        'CONCURRENT_REQUESTS': 16,
        'DOWNLOAD_DELAY': 1,
        'DEFAULT_REQUEST_HEADERS': {
            'Accept': 'application/json,text/html;q=0.9',
            'Accept-Encoding': 'gzip, deflate, br',
            'Accept-Language': 'zh-CN,zh;q=0.9',
            'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
        }
    }
    
    def make_requests_from_url(self, url):
        """自定义请求"""
        return scrapy.Request(
            url=url,
            callback=self.parse,
            errback=self.handle_error,
            meta={
                'download_timeout': 30,
                'proxy': 'http://127.0.0.1:8080'  # 可选：使用代理
            }
        )
    
    def parse(self, response):
        """解析豆瓣电影页面"""
        movies = response.css('.item')
        
        for movie in movies:
            yield {
                'title': movie.css('.title::text').get(),
                'rating': movie.css('.rating_num::text').get(),
                'url': movie.css('a::attr(href)').get(),
            }
        
        # 提取下一页
        next_url = response.css('.next a::attr(href)').get()
        if next_url:
            yield response.follow(next_url, callback=self.parse)
    
    def handle_error(self, failure):
        """错误处理"""
        self.logger.error(f"请求失败: {failure.request.url}")
        self.logger.error(f"错误信息: {failure.value}")
```

**启动和使用：**

```bash
# 1. 启动Redis服务器
redis-server

# 2. 启动爬虫（等待状态）
scrapy crawl douban_redis

# 3. 推送起始URL
redis-cli lpush douban_redis:start_urls "https://movie.douban.com/top250"

# 4. 查看Redis中的URL数量
redis-cli llen douban_redis:start_urls

# 5. 监控爬虫日志
# 可以看到爬虫自动发送GET请求并解析数据
```

---

#### 6. 注意事项

✅ **推荐做法：**
- 使用 `make_requests_from_url` 自定义请求参数
- 在 `custom_settings` 中设置默认请求头
- 使用 `errback` 处理请求失败
- 合理设置 `DOWNLOAD_DELAY` 避免被封

❌ **避免做法：**
- 不要在 `start_requests` 中硬编码URL
- 不要频繁推送大量URL导致Redis内存溢出
- 不要忘记设置 `User-Agent` 和请求间隔
- 不要在多个爬虫实例中使用相同的 `redis_key`

---

#### 7. 调试技巧

```python
# 查看Redis中待处理的URL
import redis
r = redis.Redis()
print(r.lrange('my_redis_spider:start_urls', 0, -1))

# 清空Redis队列
r.delete('my_redis_spider:start_urls')

# 监控Redis操作
redis-cli monitor
```

### 3. RedisSpider 的发包调用链

#### 完整调用链路图

```
用户推送URL到Redis
    ↓
redis-cli lpush myspider:start_urls http://example.com
    ↓
┌─────────────────────────────────────────────────┐
│  RedisSpider 内部调用链                           │
├─────────────────────────────────────────────────┤
│                                                   │
│  1. Engine 启动爬虫                               │
│     scrapy.crawler.CrawlerProcess.crawl()        │
│     ↓                                             │
│  2. Spider 初始化                                 │
│     RedisSpider.__init__()                        │
│     - 设置 redis_key                              │
│     - 连接 Redis                                  │
│     ↓                                             │
│  3. Engine 调用 start_requests()                  │
│     RedisSpider.start_requests()                  │
│     ↓                                             │
│  4. 调用 next_requests() [核心方法]               │
│     RedisMixin.next_requests()                    │
│     ↓                                             │
│  5. 从 Redis 获取 URL                             │
│     self.server.lpop(self.redis_key)              │
│     - 如果为空：阻塞等待（sleep）                  │
│     - 如果有值：继续处理                           │
│     ↓                                             │
│  6. 生成 Request 对象                             │
│     self.make_requests_from_url(url)              │
│     - 默认实现：scrapy.Request(url)               │
│     - 可重写：添加 headers/cookies/meta            │
│     ↓                                             │
│  7. 返回 Request 给 Engine                        │
│     yield request                                 │
│     ↓                                             │
│  8. Engine 调度 Request                           │
│     Scheduler.enqueue_request(request)            │
│     - RedisScheduler: 存入 Redis 队列             │
│     - 或内存 Scheduler: 存入内存队列              │
│     ↓                                             │
│  9. Downloader 获取 Request                       │
│     Downloader.fetch(request)                     │
│     ↓                                             │
│  10. 经过下载中间件                               │
│      DownloaderMiddleware.process_request()       │
│      - User-Agent 设置                            │
│      - Proxy 设置                                 │
│      - Cookies 处理                               │
│      ↓                                            │
│  11. 发送 HTTP 请求                               │
│      Twisted HTTPClient.request()                 │
│      - TCP 连接                                   │
│      - SSL/TLS 握手（HTTPS）                      │
│      - 发送 GET/POST 请求                         │
│      ↓                                            │
│  12. 接收响应                                     │
│      HTTPClient.response_received()               │
│      ↓                                            │
│  13. 经过下载中间件（响应方向）                    │
│      DownloaderMiddleware.process_response()      │
│      - 解压（gzip/brotli）                        │
│      - 编码转换                                   │
│      ↓                                            │
│  14. 返回 Response 给 Engine                      │
│      Engine.handle_response(response)             │
│      ↓                                            │
│  15. 调用回调函数                                 │
│      Spider.parse(response)                       │
│      - 解析数据                                   │
│      - yield Item / Request                       │
│      ↓                                            │
│  16. 循环处理新的 Request                         │
│      回到步骤 8                                   │
│                                                   │
└─────────────────────────────────────────────────┘
```
