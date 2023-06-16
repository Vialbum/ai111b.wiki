# 請呼叫 openai api 寫一個程式或系統

這是一個生成旅遊推薦文本的程式，使用openAI進行文本生成。

* 程式碼 .py
```
import openai

# 輸入旅遊目的地
location = input("請輸入旅遊目的地：")

# 呼叫 get_travel_recommendation 函式獲取旅遊推薦
recommendation = get_travel_recommendation(location)

def get_travel_recommendation(location):
    prompt = f"I am planning a trip to {location}. Can you recommend some must-visit places and activities?"

    openai.api_key = 'YOUR_API_KEY'

    response = openai.Completion.create(
        engine='davinci',
        prompt=prompt,
        max_tokens=100,
        temperature=0.6,
        top_p=1.0,
        n=1,
        stop=None,
        frequency_penalty=0.0,
        presence_penalty=0.0
    )

    if response and response.choices:
        recommendation = response.choices[0].text.strip()
        return recommendation

    return "Sorry, I couldn't provide any travel recommendations at the moment."



# 輸出旅遊推薦
print(recommendation)

```