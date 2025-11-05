- Web상에 존재하는 Contents를 수집하는 작업 (프로그래밍으로 자동화 가능)
- HTML 페이지를 가져와서, HTML/CSS등을 파싱하고, 필요한 데이터만 확보
#### 주요 과정
- 불러옴 → 선택 사용 → (저장)
- 대상 고려 순서 : id > class > Tag name > combine Tag and Something

### 구현 제품
#### BeautifulSoup : [Official - https://www.crummy.com/software/BeautifulSoup](https://www.crummy.com/software/BeautifulSoup)
- HTML과 XML 파일에서 데이터를 뽑아내기 위한 Python 라이브러리
```
from bs4 import BeautifulSoup
soup = BeautifulSoup(html_doc, 'html.parser')

print(soup.prettify())
```
#### **selenium : [offical : https://www.selenium.dev/](https://www.selenium.dev/)**
- 웹 브라우저를 자동화하기 위한 도구로, 동적 콘텐츠가 많은 웹사이트를 스크래핑하는 데 적합
```
from selenium import webdriver
driver = webdriver.Chrome()
driver.get("http://selenium.dev")
driver.quit()
```
#### Scrapy : [Scrapy Documentation](https://docs.scrapy.org/en/latest/)
- 웹사이트를 크롤링하고 추출된 데이터를 처리하기 위한 오픈 소스 및 협업 프레임워크입니다.
```
class QuotesSpider(scrapy.Spider):
    name = "quotes"
    start_urls = [
        "https://quotes.toscrape.com/page/1/",
        "https://quotes.toscrape.com/page/2/",
    ]
    def parse(self, response):
        page = response.url.split("/")[-2]
        filename = f"quotes-{page}.html"
        Path(filename).write_bytes(response.body)
```
#### refer 
- [[기초] Python 데이터 크롤링](https://youtube.com/playlist?list=PLhdHuKlSngGzdcrzrY6IPny5feGRoZ3Np)
