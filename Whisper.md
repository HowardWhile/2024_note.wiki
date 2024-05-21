# Whisper
參考
https://github.com/openai/whisper
https://www.kocpc.com.tw/archives/506792

## 安裝

```shell
pip install -U openai-whisper
```

## 使用

```shell
whisper --output_dir ./out --output_format all --language zh test2.mp4 --model large-v2
```
模型
small
medium
large-v2