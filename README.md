# yunduanyanzheng
通过导入文件并通过千问分析数据
import requests
import pandas as pd

# ======================== 配置区（必填修改） ========================
# 阿里云百炼平台获取API Key：https://dashscope.console.aliyun.com/
DASHSCOPE_API_KEY = "sk-ws-H.EDXYDIP.Q0Yz.MEYCIQCCXLpDKI3FFMRsWYvMiDZLgjReCfq9fcV2jNkm5NRGVQIhAIxxVXCoDh6NNqfa0tM2AvbV2Ze7CfWXQASDoQ8L3-LK"
API_URL = "https://dashscope.aliyuncs.com/api/v1/services/aigc/text-generation/generation"
MODEL_NAME = "qwen-turbo"  # 免费轻量模型，qwen-plus效果更好（消耗额度更高）
# ==================================================================

def qwen_online_chat(user_content: str):
    headers = {
        "Authorization": f"Bearer {DASHSCOPE_API_KEY}",
        "Content-Type": "application/json"
    }
    body = {
        "model": MODEL_NAME,
        "input": {
            "messages": [
                {"role": "system", "content": "你是专业销售数据分析师，回答简洁清晰，分点输出"},
                {"role": "user", "content": user_content}
            ]
        },
        "parameters": {
            "result_format": "text",
            "temperature": 0.5,
            "max_tokens": 1200
        }
    }
    try:
        resp = requests.post(API_URL, headers=headers, json=body, timeout=30)
        resp.raise_for_status()
        res = resp.json()
        if res["output"]["text"]:
            return res["output"]["text"]
        else:
            return f"接口返回异常：{res}"
    except requests.exceptions.HTTPError as err:
        return f"HTTP请求失败：{str(err)}，返回详情：{resp.text if 'resp' in locals() else '无'}"
    except Exception as err:
        return f"程序异常：{str(err)}"


if __name__ == "__main__":
    # 读取中文表头销售csv
    df = pd.read_csv("sales.csv", encoding="utf-8")
    print("===== 原始销售数据预览 =====")
    print(df.head())
    total_money = df["销售额"].sum()
    print(f"\n全部总销售额：{total_money}")

    # 拼接数据交给千问分析
    data_text = df.to_string()
    ask_prompt = f"""请根据下面的销售数据完成数据分析报告，要求：
1. 计算总销售额
2. 找出销量最高、销售额最高的商品
3. 统计各个地区的销售总额对比
4. 给出3条经营优化建议
销售数据表格：
{data_text}
"""
    # 调用千问在线API
    analysis_report = qwen_online_chat(ask_prompt)
    print("\n===== 通义千问AI分析报告 =====")
    print(analysis_report)
