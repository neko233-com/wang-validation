# wang-validation

[English](README.md) | 简体中文

输入格式校验及结构化字段错误。数字至少含一位数字，邮件及 URL 拒绝内部空白。仅基本格式校验，不代表身份或网络信任。使用 ErrorsNew 创建独立累积器，再调用实例方法。

当前 main 模块别名 Validation，入口 src/Validation.wang，清单 0.2.0 开发版本；历史 v0.1.0 标签保留，不视为当前语言验收或新标签发布。依赖使用确定提交并保留锁文件。

```sh
wang check .
wang test tests/Validation.test.wang --strict -j 1
wang test tests/Validation.test.wang --strict --wbc -j 1
wang test tests/Validation.test.wang --strict --native -j 1
```

Mac arm64、CWANG=0：VM/WBC/原生 AOT 每种 7/7 通过，无 unsupported。精确编译器 SHA 见英文文档，不代表其他平台验收。
