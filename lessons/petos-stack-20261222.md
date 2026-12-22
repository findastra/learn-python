# Python Panther meets Rift Rabbit

Open the [practice desk](../learn-python-20261008.html) in a browser. Choose exercises 7 through 9 and predict each output. The desk checks saved answers locally. It runs no Python and reads no hardware.

## Where does Python fit?

The real Launch button uses HTML and CSS for the controls, JavaScript to send a request, and a C# server to start VR programs. Imagine adding a performance report. C# could collect samples, Python could count low readings and JavaScript could display the answer. SQL would help if you wanted to compare saved sessions later.

The following examples use invented frame rates. Try them in a Python 3 interpreter if you want to change the inputs.

## 7. Rift Rabbit · Read JSON

```python
import json
request = json.loads('{"version":1,"fps":[60,45,38,41]}')
print(request["fps"][1])
```

Expected output is `45`. JSON carries data between languages. Python counts list positions from zero, so index 1 gives the second sample.

## 8. Rift Rabbit · Count slow samples

```python
fps = [60, 45, 38, 41]
print(sum(value < 45 for value in fps))
```

Expected output is `2`. Only 38 and 41 fall below 45. Each true comparison contributes one to the sum.

## 9. Rift Rabbit · Missing data

```python
fps = []
print("ready" if fps else "unavailable")
```

Expected output is `unavailable`. An empty list is false in Python. With no measurements the dashboard cannot report a successful run.

## Try one change

Change `<` to `<=` in exercise 8. Which sample now counts? The answer is 45, bringing the total to 3. This is why the dashboard and the analysis code must agree on exactly what “below” means.

See the [official PetOS language standard](https://github.com/findastra/astras-pet-os/blob/main/docs/language-stack-20261222.md) for the full stack and the example message format.
