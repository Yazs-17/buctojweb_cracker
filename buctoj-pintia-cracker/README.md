## 前情提要

> 在提醒下发现了这个僵尸项目，一直忘记push了。
>
> 此外，顺带将脚本简化了一下，同样适用于Pintia

## Main Code

```python
import pyautogui
import time
import random

min_delay = 0.01
max_delay = 0.09

def auto_type(text, min_delay=min_delay, max_delay=max_delay):
    print("请将光标放到输入框中，3秒后开始打字...")
    time.sleep(3)
    for char in text:
        pyautogui.typewrite(char)
        time.sleep(random.uniform(min_delay, max_delay))
    pyautogui.press('enter')

if __name__ == "__main__":
    text = """
    <Your Code Here>
    """
    auto_type(text)
        
```



## Requirements.txt

```txt
PyAutoGUI==0.9.54
```

