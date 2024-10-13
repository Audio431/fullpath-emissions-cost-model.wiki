composed of many tools to automate the test cases for the web browser including the API.

https://www.selenium.dev/documentation/overview/
## Selenium Web Driver API

The driver follows the standard [W3C Recommendation Dates:  05 June 2018](https://www.w3.org/TR/webdriver1/)

This API starts the process of browser controlling by creating **driver sessions** (initialise Driver class object) with Options to describe the browser option needed.
* Local driver (Python)

**Chrome**
```
def test_page_load_strategy_normal():
    options = webdriver.ChromeOptions()

    options.page_load_strategy = 'normal'
    driver = webdriver.Chrome(options=options) 

    driver.get("https://www.selenium.dev/")
    driver.quit() 
```
**Firefox**
```
def test_set_window_rect():
    options = webdriver.FirefoxOptions()
    options.set_window_rect = True # Full support in Firefox
    driver = webdriver.Firefox(options=options)

    driver.get("https://www.selenium.dev/")
    driver.quit()
```

* Remote driver (Python, Requires Selenium Grid on the end-node)

```
def test_start_remote(server):
    options = webdriver.ChromeOptions()
    driver = webdriver.Remote(command_executor=server, options=options)

    assert "localhost" in driver.command_executor._url
    driver.quit()
```
