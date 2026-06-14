# make_request_from_data 重写实战示例

## 📋 概述

本文档提供多个实际场景中重写 `make_request_from_data` 方法的完整示例，帮助您在 Scrapy-Redis 项目中实现自定义的请求构建逻辑。

---

## 🎯 示例 1：支持优先级队列的基础重写

### 场景说明
在分布式爬虫中，不同的任务有不同的优先级。我们需要从 Redis Sorted Set 中获取带优先级的任务，并正确转换为请求对象。

### 实现代码

```python
import json
import scrapy
from scrapy.http import FormRequest, Request
from scrapy_redis.spiders import RedisSpider
from scrapy_redis.utils import bytes_to_str


class PriorityRedisSpider(RedisSpider):
    """支持优先级的 Redis Spider"""
    
    name = 'priority_spider'
    redis_key = 'priority_spider:start_urls'
    
    # 自定义设置
    custom_settings = {
        'REDIS_ENCODING': 'utf-8',
    }
    
    def make_request_from_data(self, data):
        """
        重写以支持带优先级的任务数据
        
        数据格式：
        {
            "url": "https://example.com",
            "priority": "high",  # high/medium/low
            "meta": {
                "task_id": "12345"
            },
            "callback": "parse_detail"  # 指定回调函数
        }
        """
        # 解码数据
        formatted_data = bytes_to_str(data, self.redis_encoding)
        
        try:
            parameter = json.loads(formatted_data)
        except json.JSONDecodeError:
            self.logger.error(f"Invalid JSON data: {formatted_data}")
            return None
        
        # 验证 URL
        url = parameter.get('url')
        if not url:
            self.logger.warning("Missing URL in task data")
            return None
        
        # 提取参数
        priority = parameter.pop('priority', 'medium')
        callback_name = parameter.pop('callback', 'parse')
        metadata = parameter.pop('meta', {})
        
        # 根据优先级设置下载延迟
        download_delay = {
            'high': 0,
            'medium': 1,
            'low': 2
        }.get(priority, 1)
        
        # 添加优先级到 meta
        metadata['priority'] = priority
        metadata['download_delay'] = download_delay
        
        # 获取回调函数
        callback = getattr(self, callback_name, self.parse)
        
        # 创建请求对象
        request = Request(
            url=url,
            callback=callback,
            dont_filter=True,
            meta=metadata,
            priority=self._get_priority_value(priority)
        )
        
        self.logger.info(f"Created request for {url} with priority={priority}")
        return request
    
    def _get_priority_value(self, priority):
        """将优先级字符串转换为数值"""
        priority_map = {
            'high': 100,
            'medium': 50,
            'low': 10
        }
        return priority_map.get(priority, 50)
    
    def parse(self, response):
        """默认解析方法"""
        priority = response.meta.get('priority', 'unknown')
        self.logger.info(f"Parsing {response.url} (priority: {priority})")
        # 处理逻辑...
    
    def parse_detail(self, response):
        """详细页面解析"""
        task_id = response.meta.get('task_id', 'unknown')
        self.logger.info(f"Parsing detail for task {task_id}")
        # 处理逻辑...
```

### 使用示例

```python
# 向 Redis 推送不同优先级的任务
import redis
import json

r = redis.Redis(host='localhost', port=6379, db=0)

# 高优先级任务（立即执行）
high_priority_task = {
    "url": "https://example.com/urgent-page",
    "priority": "high",
    "meta": {"task_id": "urgent_001"},
    "callback": "parse_detail"
}
r.zadd('priority_spider:start_urls', {json.dumps(high_priority_task): 100})

# 普通优先级任务
normal_task = {
    "url": "https://example.com/normal-page",
    "priority": "medium",
    "meta": {"task_id": "normal_001"}
}
r.zadd('priority_spider:start_urls', {json.dumps(normal_task): 50})

# 低优先级任务
low_task = {
    "url": "https://example.com/low-priority-page",
    "priority": "low",
    "meta": {"task_id": "low_001"}
}
r.zadd('priority_spider:start_urls', {json.dumps(low_task): 10})
```

---

## 🎯 示例 2：支持动态请求头和代理

### 场景说明
在反爬严格的网站中，需要为每个请求动态设置 User-Agent、Cookie 和代理服务器。

### 实现代码

```python
import json
import random
import scrapy
from scrapy.http import Request
from scrapy_redis.spiders import RedisSpider
from scrapy_redis.utils import bytes_to_str


class AntiBlockingSpider(RedisSpider):
    """具备反反爬能力的 Redis Spider"""
    
    name = 'anti_blocking_spider'
    redis_key = 'anti_blocking_spider:start_urls'
    
    # User-Agent 池
    USER_AGENTS = [
        'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36',
        'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36',
        'Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36',
        'Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:121.0) Gecko/20100101 Firefox/121.0',
    ]
    
    # 代理池
    PROXY_POOL = [
        'http://proxy1.example.com:8080',
        'http://proxy2.example.com:8080',
        'http://proxy3.example.com:8080',
    ]
    
    def make_request_from_data(self, data):
        """
        重写以支持动态请求头和代理
        
        数据格式：
        {
            "url": "https://example.com",
            "method": "GET",
            "use_proxy": true,
            "need_cookie": true,
            "custom_headers": {
                "Referer": "https://google.com"
            },
            "meta": {
                "retry_count": 0
            }
        }
        """
        formatted_data = bytes_to_str(data, self.redis_encoding)
        
        try:
            parameter = json.loads(formatted_data)
        except json.JSONDecodeError:
            self.logger.error(f"Invalid JSON: {formatted_data}")
            return None
        
        url = parameter.get('url')
        if not url:
            return None
        
        # 提取配置
        method = parameter.pop('method', 'GET').upper()
        use_proxy = parameter.pop('use_proxy', False)
        need_cookie = parameter.pop('need_cookie', False)
        custom_headers = parameter.pop('custom_headers', {})
        metadata = parameter.pop('meta', {})
        
        # 构建请求头
        headers = self._build_headers(custom_headers)
        
        # 构建 Cookie
        cookies = self._build_cookies() if need_cookie else None
        
        # 设置代理
        if use_proxy:
            proxy = random.choice(self.PROXY_POOL)
            metadata['proxy'] = proxy
            metadata['download_timeout'] = 30
        
        # 添加重试信息
        metadata.setdefault('retry_count', 0)
        metadata['max_retries'] = 3
        
        # 创建请求
        request = Request(
            url=url,
            method=method,
            headers=headers,
            cookies=cookies,
            dont_filter=True,
            meta=metadata,
            errback=self.handle_error
        )
        
        self.logger.info(f"Request created: {url}, proxy={use_proxy}, cookies={need_cookie}")
        return request
    
    def _build_headers(self, custom_headers):
        """构建请求头"""
        headers = {
            'Accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8',
            'Accept-Language': 'en-US,en;q=0.5',
            'Accept-Encoding': 'gzip, deflate, br',
            'Connection': 'keep-alive',
            'Upgrade-Insecure-Requests': '1',
        }
        
        # 随机 User-Agent
        headers['User-Agent'] = random.choice(self.USER_AGENTS)
        
        # 合并自定义请求头
        headers.update(custom_headers)
        
        return headers
    
    def _build_cookies(self):
        """构建 Cookie"""
        # 这里可以从数据库或缓存中获取有效的 Cookie
        return {
            'session_id': 'abc123xyz',
            'user_token': 'token456'
        }
    
    def handle_error(self, failure):
        """错误处理"""
        request = failure.request
        retry_count = request.meta.get('retry_count', 0)
        max_retries = request.meta.get('max_retries', 3)
        
        if retry_count < max_retries:
            request.meta['retry_count'] = retry_count + 1
            self.logger.warning(f"Retrying {request.url} ({retry_count + 1}/{max_retries})")
            yield request
        else:
            self.logger.error(f"Failed to fetch {request.url} after {max_retries} retries")
    
    def parse(self, response):
        self.logger.info(f"Successfully parsed {response.url}")
        # 处理逻辑...
```

### 使用示例

```python
import redis
import json

r = redis.Redis()

# 需要代理和 Cookie 的请求
task_with_proxy = {
    "url": "https://example.com/protected-page",
    "method": "GET",
    "use_proxy": True,
    "need_cookie": True,
    "custom_headers": {
        "Referer": "https://google.com/search?q=test"
    },
    "meta": {
        "task_type": "protected"
    }
}
r.lpush('anti_blocking_spider:start_urls', json.dumps(task_with_proxy))

# 普通请求
simple_task = {
    "url": "https://example.com/public-page",
    "use_proxy": False
}
r.lpush('anti_blocking_spider:start_urls', json.dumps(simple_task))
```

---

## 🎯 示例 3：支持 POST 请求和表单提交

### 场景说明
很多网站需要通过 POST 请求提交表单数据进行登录或搜索。此示例展示如何处理复杂的 POST 请求。

### 实现代码

```python
import json
import hashlib
import time
import scrapy
from scrapy.http import FormRequest
from scrapy_redis.spiders import RedisSpider
from scrapy_redis.utils import bytes_to_str


class FormSubmissionSpider(RedisSpider):
    """支持表单提交的 Redis Spider"""
    
    name = 'form_spider'
    redis_key = 'form_spider:start_urls'
    
    def make_request_from_data(self, data):
        """
        重写以支持复杂的表单提交
        
        数据格式：
        {
            "url": "https://example.com/login",
            "request_type": "form",  # form/json/urlencoded
            "method": "POST",
            "form_data": {
                "username": "user123",
                "password": "pass123"
            },
            "headers": {
                "Content-Type": "application/x-www-form-urlencoded"
            },
            "meta": {
                "action": "login"
            },
            "dont_redirect": false
        }
        """
        formatted_data = bytes_to_str(data, self.redis_encoding)
        
        try:
            parameter = json.loads(formatted_data)
        except json.JSONDecodeError:
            self.logger.error(f"Invalid JSON: {formatted_data}")
            return None
        
        url = parameter.get('url')
        if not url:
            return None
        
        # 提取参数
        request_type = parameter.pop('request_type', 'form')
        method = parameter.pop('method', 'POST').upper()
        form_data = parameter.pop('form_data', {})
        headers = parameter.pop('headers', {})
        metadata = parameter.pop('meta', {})
        dont_redirect = parameter.pop('dont_redirect', False)
        
        # 根据请求类型处理表单数据
        if request_type == 'json':
            # JSON 格式的请求体
            headers.setdefault('Content-Type', 'application/json')
            body = json.dumps(form_data)
            
            request = scrapy.Request(
                url=url,
                method=method,
                headers=headers,
                body=body,
                dont_filter=True,
                dont_redirect=dont_redirect,
                meta=metadata,
                callback=self.handle_response,
                errback=self.handle_error
            )
        
        elif request_type == 'form':
            # 传统表单格式
            headers.setdefault('Content-Type', 'application/x-www-form-urlencoded')
            
            request = FormRequest(
                url=url,
                method=method,
                headers=headers,
                formdata=form_data,
                dont_filter=True,
                dont_redirect=dont_redirect,
                meta=metadata,
                callback=self.handle_response,
                errback=self.handle_error
            )
        
        else:  # urlencoded
            # URL 编码格式
            headers.setdefault('Content-Type', 'application/x-www-form-urlencoded')
            query_string = '&'.join([f"{k}={v}" for k, v in form_data.items()])
            
            request = scrapy.Request(
                url=url,
                method=method,
                headers=headers,
                body=query_string,
                dont_filter=True,
                dont_redirect=dont_redirect,
                meta=metadata,
                callback=self.handle_response,
                errback=self.handle_error
            )
        
        self.logger.info(f"Form request created: {url}, type={request_type}")
        return request
    
    def handle_response(self, response):
        """处理响应"""
        action = response.meta.get('action', 'unknown')
        self.logger.info(f"Response received for action: {action}, status: {response.status}")
        
        # 根据 action 进行不同的处理
        if action == 'login':
            return self.parse_login(response)
        elif action == 'search':
            return self.parse_search(response)
        else:
            return self.parse(response)
    
    def parse_login(self, response):
        """处理登录响应"""
        if '欢迎' in response.text or 'welcome' in response.text.lower():
            self.logger.info("Login successful!")
            # 登录后可以继续抓取其他页面
        else:
            self.logger.error("Login failed!")
    
    def parse_search(self, response):
        """处理搜索结果"""
        # 解析搜索结果
        pass
    
    def handle_error(self, failure):
        """错误处理"""
        self.logger.error(f"Request failed: {failure.value}")
    
    def parse(self, response):
        """默认解析"""
        pass
```

### 使用示例

```python
import redis
import json

r = redis.Redis()

# 登录请求
login_task = {
    "url": "https://example.com/api/login",
    "request_type": "json",
    "method": "POST",
    "form_data": {
        "username": "crawler_user",
        "password": "secure_password",
        "remember_me": True
    },
    "headers": {
        "X-Requested-With": "XMLHttpRequest"
    },
    "meta": {
        "action": "login"
    }
}
r.lpush('form_spider:start_urls', json.dumps(login_task))

# 搜索请求
search_task = {
    "url": "https://example.com/search",
    "request_type": "form",
    "method": "POST",
    "form_data": {
        "keyword": "python scrapy",
        "category": "books",
        "page": 1,
        "sort": "relevance"
    },
    "meta": {
        "action": "search"
    }
}
r.lpush('form_spider:start_urls', json.dumps(search_task))
```

---

## 🎯 示例 4：支持任务去重和速率限制

### 场景说明
避免重复抓取相同的 URL，并对特定域名实施速率限制。

### 实现代码

```python
import json
import time
import hashlib
from urllib.parse import urlparse
import scrapy
from scrapy.http import Request
from scrapy_redis.spiders import RedisSpider
from scrapy_redis.utils import bytes_to_str


class RateLimitedSpider(RedisSpider):
    """带速率限制和去重的 Redis Spider"""
    
    name = 'rate_limited_spider'
    redis_key = 'rate_limited_spider:start_urls'
    
    # 域名速率限制配置（秒）
    DOMAIN_DELAY = {
        'example.com': 2,
        'test.com': 5,
        'default': 1
    }
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # 记录每个域名的最后请求时间
        self.domain_last_request = {}
        # 已处理的 URL 指纹集合
        self.processed_urls = set()
    
    def make_request_from_data(self, data):
        """
        重写以支持去重和速率限制
        
        数据格式：
        {
            "url": "https://example.com/page",
            "skip_dup_check": false,
            "priority": 50,
            "meta": {
                "task_id": "12345"
            }
        }
        """
        formatted_data = bytes_to_str(data, self.redis_encoding)
        
        try:
            parameter = json.loads(formatted_data)
        except json.JSONDecodeError:
            return None
        
        url = parameter.get('url')
        if not url:
            return None
        
        skip_dup_check = parameter.pop('skip_dup_check', False)
        priority = parameter.pop('priority', 50)
        metadata = parameter.pop('meta', {})
        
        # URL 去重检查
        url_fingerprint = self._get_url_fingerprint(url)
        if not skip_dup_check and url_fingerprint in self.processed_urls:
            self.logger.debug(f"Skipping duplicate URL: {url}")
            return None
        
        # 速率限制
        domain = urlparse(url).netloc
        delay = self._get_domain_delay(domain)
        
        last_request_time = self.domain_last_request.get(domain, 0)
        current_time = time.time()
        
        if current_time - last_request_time < delay:
            wait_time = delay - (current_time - last_request_time)
            self.logger.info(f"Rate limit for {domain}, waiting {wait_time:.2f}s")
            time.sleep(wait_time)
        
        # 更新最后请求时间
        self.domain_last_request[domain] = time.time()
        
        # 标记为已处理
        if not skip_dup_check:
            self.processed_urls.add(url_fingerprint)
        
        # 添加元数据
        metadata['domain'] = domain
        metadata['timestamp'] = time.time()
        metadata['url_fingerprint'] = url_fingerprint
        
        # 创建请求
        request = Request(
            url=url,
            dont_filter=True,  # 禁用 Scrapy 自带的去重
            priority=priority,
            meta=metadata,
            callback=self.parse
        )
        
        self.logger.info(f"Request scheduled: {url} (delay: {delay}s)")
        return request
    
    def _get_url_fingerprint(self, url):
        """生成 URL 指纹"""
        # 移除查询参数中的时间戳等动态部分
        parsed = urlparse(url)
        # 只考虑 scheme + netloc + path
        normalized = f"{parsed.scheme}://{parsed.netloc}{parsed.path}"
        return hashlib.md5(normalized.encode()).hexdigest()
    
    def _get_domain_delay(self, domain):
        """获取域名的请求间隔"""
        # 精确匹配
        if domain in self.DOMAIN_DELAY:
            return self.DOMAIN_DELAY[domain]
        
        # 后缀匹配
        for key, value in self.DOMAIN_DELAY.items():
            if domain.endswith(key):
                return value
        
        return self.DOMAIN_DELAY['default']
    
    def parse(self, response):
        domain = response.meta.get('domain', 'unknown')
        self.logger.info(f"Parsing {response.url} from {domain}")
        # 处理逻辑...
```

### 使用示例

```python
import redis
import json

r = redis.Redis()

# 正常任务
task1 = {
    "url": "https://example.com/page1",
    "priority": 50
}
r.lpush('rate_limited_spider:start_urls', json.dumps(task1))

# 跳过去重检查（强制重新抓取）
task2 = {
    "url": "https://example.com/page1",
    "skip_dup_check": True,
    "priority": 100
}
r.lpush('rate_limited_spider:start_urls', json.dumps(task2))

# 不同域名的任务
task3 = {
    "url": "https://test.com/data",
    "priority": 50
}
r.lpush('rate_limited_spider:start_urls', json.dumps(task3))
```

---

## 🎯 示例 5：完整的电商爬虫实战

### 场景说明
一个完整的电商网站爬虫，支持商品列表页、详情页、评论页的级联抓取。

### 实现代码

```python
import json
import time
from datetime import datetime
import scrapy
from scrapy.http import Request, FormRequest
from scrapy_redis.spiders import RedisSpider
from scrapy_redis.utils import bytes_to_str


class EcommerceSpider(RedisSpider):
    """电商网站爬虫"""
    
    name = 'ecommerce_spider'
    redis_key = 'ecommerce_spider:start_urls'
    
    custom_settings = {
        'CONCURRENT_REQUESTS': 8,
        'DOWNLOAD_DELAY': 1,
        'COOKIES_ENABLED': True,
    }
    
    def make_request_from_data(self, data):
        """
        电商爬虫的请求构建器
        
        数据格式：
        {
            "url": "https://shop.example.com/products",
            "page_type": "list",  # list/detail/review/search
            "method": "GET",
            "params": {
                "category": "electronics",
                "page": 1
            },
            "meta": {
                "product_id": null,
                "category": "electronics",
                "depth": 0
            }
        }
        """
        formatted_data = bytes_to_str(data, self.redis_encoding)
        
        try:
            parameter = json.loads(formatted_data)
        except json.JSONDecodeError:
            self.logger.error(f"Invalid JSON: {formatted_data}")
            return None
        
        url = parameter.get('url')
        if not url:
            return None
        
        # 提取参数
        page_type = parameter.pop('page_type', 'list')
        method = parameter.pop('method', 'GET').upper()
        params = parameter.pop('params', {})
        metadata = parameter.pop('meta', {})
        
        # 根据页面类型构建不同的请求
        if page_type == 'search':
            return self._build_search_request(url, method, params, metadata)
        elif page_type == 'list':
            return self._build_list_request(url, method, params, metadata)
        elif page_type == 'detail':
            return self._build_detail_request(url, method, params, metadata)
        elif page_type == 'review':
            return self._build_review_request(url, method, params, metadata)
        else:
            return self._build_default_request(url, method, params, metadata)
    
    def _build_search_request(self, url, method, params, metadata):
        """构建搜索请求"""
        # 添加搜索特定的 headers
        headers = {
            'X-Requested-With': 'XMLHttpRequest',
            'Accept': 'application/json, text/javascript, */*; q=0.01'
        }
        
        metadata['page_type'] = 'search'
        metadata['search_keyword'] = params.get('keyword', '')
        metadata['depth'] = metadata.get('depth', 0) + 1
        
        # 搜索通常是 POST 请求
        if method == 'POST':
            return FormRequest(
                url=url,
                method=method,
                headers=headers,
                formdata=params,
                dont_filter=True,
                meta=metadata,
                callback=self.parse_search_results
            )
        else:
            # GET 请求，将参数附加到 URL
            query_string = '&'.join([f"{k}={v}" for k, v in params.items()])
            full_url = f"{url}?{query_string}" if '?' not in url else f"{url}&{query_string}"
            
            return Request(
                url=full_url,
                method=method,
                headers=headers,
                dont_filter=True,
                meta=metadata,
                callback=self.parse_search_results
            )
    
    def _build_list_request(self, url, method, params, metadata):
        """构建列表页请求"""
        metadata['page_type'] = 'list'
        metadata['category'] = params.get('category', '')
        metadata['current_page'] = params.get('page', 1)
        metadata['depth'] = metadata.get('depth', 0) + 1
        
        query_string = '&'.join([f"{k}={v}" for k, v in params.items()])
        full_url = f"{url}?{query_string}" if '?' not in url else f"{url}&{query_string}"
        
        return Request(
            url=full_url,
            method=method,
            dont_filter=True,
            meta=metadata,
            callback=self.parse_list_page
        )
    
    def _build_detail_request(self, url, method, params, metadata):
        """构建详情页请求"""
        product_id = metadata.get('product_id')
        if not product_id:
            # 从 URL 中提取 product_id
            product_id = url.split('/')[-1].split('.')[0]
        
        metadata['page_type'] = 'detail'
        metadata['product_id'] = product_id
        metadata['depth'] = metadata.get('depth', 0) + 1
        
        return Request(
            url=url,
            method=method,
            dont_filter=True,
            meta=metadata,
            callback=self.parse_product_detail
        )
    
    def _build_review_request(self, url, method, params, metadata):
        """构建评论页请求"""
        metadata['page_type'] = 'review'
        metadata['product_id'] = metadata.get('product_id')
        metadata['review_page'] = params.get('page', 1)
        metadata['depth'] = metadata.get('depth', 0) + 1
        
        headers = {
            'Accept': 'application/json, text/plain, */*',
            'X-Requested-With': 'XMLHttpRequest'
        }
        
        query_string = '&'.join([f"{k}={v}" for k, v in params.items()])
        full_url = f"{url}?{query_string}" if '?' not in url else f"{url}&{query_string}"
        
        return Request(
            url=full_url,
            method=method,
            headers=headers,
            dont_filter=True,
            meta=metadata,
            callback=self.parse_reviews
        )
    
    def _build_default_request(self, url, method, params, metadata):
        """构建默认请求"""
        metadata['depth'] = metadata.get('depth', 0) + 1
        
        return Request(
            url=url,
            method=method,
            dont_filter=True,
            meta=metadata,
            callback=self.parse
        )
    
    def parse_search_results(self, response):
        """解析搜索结果"""
        keyword = response.meta.get('search_keyword', '')
        self.logger.info(f"Parsing search results for: {keyword}")
        
        # 解析搜索结果，提取商品 ID
        # 假设返回的是 JSON
        try:
            data = response.json()
            products = data.get('products', [])
            
            for product in products:
                product_id = product.get('id')
                product_url = f"https://shop.example.com/product/{product_id}"
                
                # 创建详情页请求
                yield Request(
                    url=product_url,
                    meta={
                        'product_id': product_id,
                        'page_type': 'detail',
                        'category': response.meta.get('category'),
                        'depth': response.meta.get('depth', 0) + 1
                    },
                    callback=self.parse_product_detail
                )
        except Exception as e:
            self.logger.error(f"Failed to parse search results: {e}")
    
    def parse_list_page(self, response):
        """解析列表页"""
        category = response.meta.get('category', '')
        page = response.meta.get('current_page', 1)
        
        self.logger.info(f"Parsing {category} list page {page}")
        
        # 提取商品链接
        product_links = response.css('a.product-link::attr(href)').getall()
        for link in product_links:
            yield response.follow(link, callback=self.parse_product_detail)
        
        # 翻页
        if page < 10:  # 最多抓10页
            next_page = page + 1
            list_url = f"https://shop.example.com/category/{category}?page={next_page}"
            
            yield Request(
                url=list_url,
                meta={
                    'page_type': 'list',
                    'category': category,
                    'current_page': next_page,
                    'depth': response.meta.get('depth', 0) + 1
                },
                callback=self.parse_list_page
            )
    
    def parse_product_detail(self, response):
        """解析商品详情"""
        product_id = response.meta.get('product_id', '')
        
        self.logger.info(f"Parsing product detail: {product_id}")
        
        # 提取商品信息
        item = {
            'product_id': product_id,
            'title': response.css('h1.product-title::text').get(),
            'price': response.css('span.price::text').get(),
            'description': response.css('div.description::text').get(),
            'crawl_time': datetime.now().isoformat(),
        }
        
        yield item
        
        # 抓取评论
        review_url = f"https://shop.example.com/api/reviews/{product_id}"
        yield Request(
            url=review_url,
            meta={
                'page_type': 'review',
                'product_id': product_id,
                'depth': response.meta.get('depth', 0) + 1
            },
            callback=self.parse_reviews
        )
    
    def parse_reviews(self, response):
        """解析评论"""
        product_id = response.meta.get('product_id', '')
        
        try:
            data = response.json()
            reviews = data.get('reviews', [])
            
            for review in reviews:
                yield {
                    'product_id': product_id,
                    'review_id': review.get('id'),
                    'rating': review.get('rating'),
                    'comment': review.get('comment'),
                    'reviewer': review.get('user'),
                    'crawl_time': datetime.now().isoformat(),
                }
        except Exception as e:
            self.logger.error(f"Failed to parse reviews for {product_id}: {e}")
    
    def parse(self, response):
        """默认解析方法"""
        self.logger.info(f"Parsing {response.url}")
```

### 使用示例

```python
import redis
import json

r = redis.Redis()

# 1. 搜索商品
search_task = {
    "url": "https://shop.example.com/api/search",
    "page_type": "search",
    "method": "POST",
    "params": {
        "keyword": "laptop",
        "category": "electronics",
        "min_price": 1000,
        "max_price": 5000
    },
    "meta": {
        "category": "electronics"
    }
}
r.lpush('ecommerce_spider:start_urls', json.dumps(search_task))

# 2. 直接访问分类列表页
list_task = {
    "url": "https://shop.example.com/category/books",
    "page_type": "list",
    "params": {
        "category": "books",
        "page": 1,
        "sort": "bestseller"
    },
    "meta": {
        "category": "books"
    }
}
r.lpush('ecommerce_spider:start_urls', json.dumps(list_task))

# 3. 直接抓取特定商品详情
detail_task = {
    "url": "https://shop.example.com/product/12345",
    "page_type": "detail",
    "meta": {
        "product_id": "12345"
    }
}
r.lpush('ecommerce_spider:start_urls', json.dumps(detail_task))
```

---

## 📊 各示例对比

| 示例 | 适用场景 | 核心特性 | 复杂度 |
|------|---------|---------|--------|
| 示例 1 | 任务调度 | 优先级队列、自定义回调 | ⭐⭐ |
| 示例 2 | 反反爬 | 动态 UA、代理池、Cookie | ⭐⭐⭐ |
| 示例 3 | 表单提交 | POST 请求、多种编码格式 | ⭐⭐⭐ |
| 示例 4 | 大规模爬取 | URL 去重、速率限制 | ⭐⭐⭐⭐ |
| 示例 5 | 电商爬虫 | 多级页面、级联抓取 | ⭐⭐⭐⭐⭐ |

---

## 🔧 通用最佳实践

### 1. **始终进行错误处理**

```python
def make_request_from_data(self, data):
    try:
        # 数据处理逻辑
        pass
    except Exception as e:
        self.logger.error(f"Error processing data: {e}", exc_info=True)
        return None
```

### 2. **验证必要字段**

```python
url = parameter.get('url')
if not url:
    self.logger.warning("Missing URL")
    return None

# 验证 URL 格式
if not url.startswith(('http://', 'https://')):
    self.logger.warning(f"Invalid URL format: {url}")
    return None
```

### 3. **合理使用日志**

```python
# INFO: 重要事件
self.logger.info(f"Request created for {url}")

# DEBUG: 调试信息
self.logger.debug(f"Processing data: {parameter}")

# WARNING: 警告但不中断
self.logger.warning(f"Missing optional field: meta")

# ERROR: 错误但可恢复
self.logger.error(f"Failed to parse JSON: {e}")
```

### 4. **保持返回值一致性**

```python
# 推荐：统一返回 None 表示失败
return None

# 或者：统一返回空列表
return []

# 不要混用！
```

### 5. **文档化数据格式**

在 docstring 中清晰说明期望的数据格式：

```python
def make_request_from_data(self, data):
    """
    数据格式：
    {
        "url": "必填，字符串",
        "method": "可选，默认 GET",
        "meta": "可选，字典",
        ...
    }
    """
```

---

## 🎓 总结

重写 `make_request_from_data` 可以让您：

✅ **灵活控制请求构建** - 根据业务需求定制请求参数  
✅ **实现高级功能** - 优先级、速率限制、去重等  
✅ **优化爬取策略** - 动态调整请求头、代理等  
✅ **适应复杂场景** - 表单提交、API 调用等  

选择适合您项目需求的示例进行参考和修改！

---

*文档生成时间：2026-06-14*
