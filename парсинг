from datetime import datetime
import requests
from bs4 import BeautifulSoup as BS

BASE_URL = 'https://ru.sputnik.kg'
URL = 'https://ru.sputnik.kg/Kyrgyzstan/'
HEADERS = {
    'Accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8',
    'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36'
}


def get_html(url):
    return requests.get(url, headers=HEADERS, timeout=10)


def get_data(html):
    bs = BS(html, features='html.parser')
    items = bs.find_all('div', class_='list__item')
    
    # Текущая дата в формате ГГГГММДД (например, '20261207')
    today_str = datetime.now().strftime('%Y%m%d')
    news_list = []

    for item in items:
        title_tag = item.find('a', class_='list__title')
        date_tag = item.find('div', class_='list__date')

        if not title_tag:
            continue

        href = title_tag.get('href', '')
        
        # Берем только те новости, в ссылке которых есть сегодняшняя дата
        if f'/{today_str}/' in href:
            full_link = href if href.startswith('http') else BASE_URL + href
            news_list.append({
                'time': date_tag.get_text(strip=True) if date_tag else '',
                'title': title_tag.get_text(strip=True),
                'link': full_link
            })

    return news_list


def parsing_sputnik():
    response = get_html(URL)
    if response.status_code == 200:
        return get_data(response.text)
    else:
        raise Exception(f'Ошибка парсинга! Код: {response.status_code}')


if __name__ == '__main__':
    today_news = parsing_sputnik()
    
    if not today_news:
        print('За сегодня новостей пока нет (или сайт изменил верстку).')
    else:
        for i, news in enumerate(today_news, 1):
            print(f"{i}. [{news['time']}] {news['title']}")
            print(f"   Ссылка: {news['link']}\n")