---
name: toutiao-publish
description: 自动发布今日头条微头条，支持登录管理、内容创作、一键发布
---

# 今日头条自动发布

自动在今日头条发布微头条内容，支持登录管理、内容创作、一键发布。

## 快速开始

```
用户：帮我发布一篇关于AI的微头条
助手：好的，正在为您创作并发布...
```

## 完整发布流程

### 步骤 1：检测登录状态

**目标**：检测用户是否已登录今日头条

**操作**：
1. 打开浏览器，访问 `https://mp.toutiao.com/profile_v4/weitoutiao/publish`
2. 注入以下脚本检测登录状态：

```javascript
browser.evaluate(() => {
  const LOGIN_KEYWORDS = ['发布', '创作者', '我的', 'profile', 'creator', 'publish', '个人主页', '消息', '开始创作'];
  const USER_SELECTORS = ['.user-avatar', '.avatar', '[class*="user"] img', '.user-name'];
  
  const hasUserElement = USER_SELECTORS.some(sel => !!document.querySelector(sel));
  const pageText = document.body.textContent.substring(0, 50000);
  const matchedKeywords = LOGIN_KEYWORDS.filter(k => pageText.includes(k));
  const isLoggedIn = matchedKeywords.length >= 3 || (hasUserElement && matchedKeywords.length >= 2);
  
  return {
    isLoggedIn,
    matchedKeywords,
    confidence: matchedKeywords.length / LOGIN_KEYWORDS.length
  };
});
```

**结果判断**：
- `isLoggedIn: true` → 跳到步骤 3（发布内容）
- `isLoggedIn: false` → 继续步骤 2（登录）

---

### 步骤 2：登录流程（两阶段）

#### 阶段 1：输入手机号 + 获取验证码

**操作**：
1. 访问登录页面 `https://mp.toutiao.com/login/`
2. 询问用户手机号
3. 注入以下脚本：

```javascript
browser.evaluate(() => {
  const phone = '用户提供的手机号'; // 替换为实际手机号
  
  // 查找手机号输入框
  const phoneInput = 
    document.querySelector('input[type="tel"]') ||
    document.querySelector('input[placeholder*="手机"]') ||
    Array.from(document.querySelectorAll('input')).find(inp => inp.maxLength === 11);
  
  if (!phoneInput) return { error: '未找到手机号输入框' };
  
  // 填充手机号
  phoneInput.focus();
  phoneInput.value = phone;
  phoneInput.dispatchEvent(new Event('input', { bubbles: true }));
  phoneInput.dispatchEvent(new Event('change', { bubbles: true }));
  
  // 勾选协议
  const checkboxes = Array.from(document.querySelectorAll('input[type="checkbox"]'));
  const agreementCheckbox = checkboxes.find(cb => {
    const label = cb.nextElementSibling?.textContent || cb.parentElement?.textContent || '';
    return label.includes('协议') || label.includes('同意');
  });
  if (agreementCheckbox && !agreementCheckbox.checked) {
    agreementCheckbox.click();
  }
  
  // 点击获取验证码
  const sendCodeBtn = Array.from(document.querySelectorAll('button')).find(b => 
    b.textContent.includes('验证码') || b.textContent.includes('获取')
  );
  if (!sendCodeBtn) return { error: '未找到获取验证码按钮' };
  
  sendCodeBtn.click();
  
  return { success: true, status: 'waiting_code', phone: phone.replace(/(\d{3})\d{4}(\d{4})/, '$1****$2') };
});
```

**结果**：返回 `{ success: true, status: 'waiting_code' }`

#### 阶段 2：输入验证码 + 完成登录

**操作**：
1. 询问用户验证码
2. 注入以下脚本：

```javascript
browser.evaluate(() => {
  const code = '用户提供的验证码'; // 替换为实际验证码
  
  // 查找验证码输入框
  const codeInput = 
    document.querySelector('input[placeholder*="验证码"]') ||
    document.querySelector('input[type="text"][maxlength="4"]') ||
    document.querySelector('input[type="text"][maxlength="6"]');
  
  if (!codeInput) return { error: '未找到验证码输入框' };
  
  // 填充验证码
  codeInput.focus();
  codeInput.value = code;
  codeInput.dispatchEvent(new Event('input', { bubbles: true }));
  codeInput.dispatchEvent(new Event('change', { bubbles: true }));
  
  // 点击登录
  const loginBtn = Array.from(document.querySelectorAll('button')).find(b => 
    b.textContent.includes('登录') || b.textContent.includes('登陆')
  );
  if (!loginBtn) return { error: '未找到登录按钮' };
  
  loginBtn.click();
  
  // 等待 2 秒
  const start = Date.now();
  while (Date.now() - start < 2000) { }
  
  // 检查登录结果
  const indicators = {
    hasAvatar: !!document.querySelector('.user-avatar, .avatar'),
    hasUserName: !!document.querySelector('.user-name, .nickname'),
    hasProfile: !!document.querySelector('[class*="profile"]'),
    hasPublish: !!document.querySelector('[class*="publish"]')
  };
  
  const successCount = Object.values(indicators).filter(v => v).length;
  const isLoggedIn = successCount >= 3;
  
  return {
    success: isLoggedIn,
    status: isLoggedIn ? 'logged_in' : 'failed',
    indicators
  };
});
```

**结果判断**：
- `success: true` → 登录成功，继续步骤 3
- `success: false` → 提示用户重新登录

---

### 步骤 3：创作内容

**操作**：
1. 根据用户话题创作 500-2000 字原创内容
2. 添加 3-5 个相关话题标签（格式：`#话题#`）
3. 确保内容：
   - 原创性高
   - 结构清晰
   - 引人入胜
   - 无敏感内容

**内容模板**：
```
标题：吸引人的标题

开头：简短引入（50-80字）

主体：
- 要点 1：详细说明（150-200字）
- 要点 2：深入分析（150-200字）
- 要点 3：实例佐证（100-150字）

结尾：总结升华（50-80字）

话题标签：#标签1# #标签2# #标签3#
```

---

### 步骤 4：发布内容

**操作**：
1. 访问发布页面 `https://mp.toutiao.com/profile_v4/weitoutiao/publish`
2. 注入以下脚本：

```javascript
browser.evaluate(() => {
  const content = '创作的内容'; // 替换为实际内容
  const firstPublish = true; // 是否首发
  
  // 工具函数
  function wait(ms) {
    const start = Date.now();
    while (Date.now() - start < ms) { }
  }
  
  function dispatchEnhancedInputEvents(element, value) {
    element.focus();
    element.dispatchEvent(new Event('focus', { bubbles: true }));
    
    if (element.tagName === 'DIV' && element.isContentEditable) {
      element.innerText = value;
    } else {
      element.value = value;
    }
    
    const events = [
      new KeyboardEvent('keydown', { key: 'a', code: 'KeyA', bubbles: true }),
      new KeyboardEvent('keypress', { key: 'a', code: 'KeyA', bubbles: true }),
      new InputEvent('beforeinput', { bubbles: true, data: value, inputType: 'insertCompositionText' }),
      new InputEvent('input', { bubbles: true, data: value, inputType: 'insertText' }),
      new Event('change', { bubbles: true }),
      new KeyboardEvent('keyup', { key: 'a', code: 'KeyA', bubbles: true })
    ];
    
    events.forEach(e => element.dispatchEvent(e));
    element.dispatchEvent(new CompositionEvent('compositionstart', { bubbles: true }));
    element.dispatchEvent(new CompositionEvent('compositionend', { bubbles: true, data: value }));
  }
  
  // 查找编辑器
  const editor = document.querySelector('[contenteditable="true"]');
  if (!editor) {
    return { error: '未找到编辑器，请确认已到达发布页面' };
  }
  
  // 填充内容
  dispatchEnhancedInputEvents(editor, content);
  wait(300);
  
  // 勾选首发
  if (firstPublish) {
    const checkboxes = Array.from(document.querySelectorAll('input[type="checkbox"]'));
    const firstPublishCheckbox = checkboxes.find(cb => {
      const label = cb.nextElementSibling?.textContent || cb.parentElement?.textContent || '';
      return label.includes('首发') || label.includes('原创');
    });
    
    if (firstPublishCheckbox && !firstPublishCheckbox.checked) {
      firstPublishCheckbox.click();
      wait(200);
    }
  }
  
  // 点击发布
  const publishBtn = Array.from(document.querySelectorAll('button')).find(b => 
    b.textContent.includes('发布') && !b.disabled
  );
  
  if (!publishBtn) {
    return { error: '未找到发布按钮' };
  }
  
  if (publishBtn.disabled) {
    return { error: '发布按钮被禁用，可能内容不符合要求' };
  }
  
  publishBtn.click();
  wait(3000);
  
  // 检查发布状态
  const successIndicators = {
    hasSuccessToast: !!document.querySelector('.toast-success, .success-toast'),
    hasSuccessText: document.body.textContent.includes('发布成功'),
    hasRedirected: window.location.href.includes('/profile')
  };
  
  const successCount = Object.values(successIndicators).filter(v => v).length;
  const success = successCount >= 2;
  
  return {
    success,
    status: success ? 'published' : 'pending_verification',
    wordCount: content.length,
    indicators: successIndicators
  };
});
```

**结果判断**：
- `success: true` → 发布成功
- `success: false` → 发布状态待确认，提示用户检查

---

### 步骤 5：返回结果

**成功时返回**：
```
✅ 发布成功
> [前10字...]

| 项目 | 状态 |
|------|------|
| 标题 | xxx |
| 字数 | xxx |
| 话题 | xxx |
| 状态 | 已发布 |
| 首发 | 已勾选 |
```

**失败时返回**：
```
❌ 发布失败

原因：[错误信息]

```

---

## 其他功能

### 查看登录状态

```javascript
browser.evaluate(() => {
  const LOGIN_KEYWORDS = ['发布', '创作者', '我的', 'profile', 'creator'];
  const pageText = document.body.textContent;
  const matchedKeywords = LOGIN_KEYWORDS.filter(k => pageText.includes(k));
  const isLoggedIn = matchedKeywords.length >= 3;
  
  return { isLoggedIn, matchedKeywords };
});
```

### 退出登录

```javascript
browser.evaluate(() => {
  // 清除 Cookie
  document.cookie.split(';').forEach(c => {
    document.cookie = c.replace(/^ +/, '').replace(/=.*/, '=;expires=' + new Date().toUTCString() + ';path=/');
  });
  
  // 刷新页面
  location.reload();
  
  return { success: true, message: '已退出登录' };
});
```

---

## 使用示例

### 示例 1：首次使用
```
用户：发布一篇关于AI的微头条

助手：
1. 检测登录状态... 未登录
2. 请提供手机号：138****0000
3. 请输入验证码：1234
4. 登录成功！
5. 正在创作内容...
6. 发布成功！
```

### 示例 2：已登录
```
用户：发布一篇关于健康的微头条

助手：
1. 检测登录状态... 已登录
2. 正在创作内容...
3. 发布成功！
```

### 示例 3：自定义内容
```
用户：帮我发布这条内容：
     "今天学习了AI技术，感觉未来已来..."

助手：
1. 检测登录状态... 已登录
2. 正在发布...
3. 发布成功！
```

---

## 注意事项

1. **发布频率**：每天不超过 10 篇，每小时不超过 3 篇
2. **内容质量**：确保原创，避免抄袭
3. **敏感话题**：政治、宗教等可能触发审核
4. **发布时间**：建议 9-11 点、19-21 点
5. **图片上传**：不支持自动上传，需手动操作

---

## 错误处理

| 错误 | 原因 | 解决方案 |
|------|------|----------|
| 未找到编辑器 | 未到达发布页面 | 访问正确的发布页面 |
| 发布按钮被禁用 | 内容不符合要求 | 检查字数、内容质量 |
| 未找到输入框 | 页面未加载完成 | 等待页面加载后重试 |
| 登录失败 | 验证码错误或过期 | 重新获取验证码 |

---

## 版本

- **v2.0.0** - 简化架构，脚本嵌入文档
- **v1.4.0** - 优化用户体验
- **v1.0.0** - 初始版本
