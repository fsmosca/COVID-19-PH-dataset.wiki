### Print the top 10 cities with most number of cases

```python
import covidphi

def topcases(num_city=50):
    print(f'Top {num_city} cities with most number of confirmed cases:')
    covid = covidphi.DangerousCovid()
    ret = []
    for city in covid.cities(covid=True):
        dic = {}
        cc = covid.cases(city=city, days=1, cumulative=True)
        dic.update({'Date': cc[0]['Date']})
        dic.update({'City': cc[0]['City']})
        dic.update({'Count': cc[0]['Count']})
        ret.append(dic)

    ret = sorted(ret, key=lambda s: s['Count'], reverse=True)
    for rank, citydict in enumerate(ret):
        print(citydict)
        if rank >= num_city - 1:
            break

if __name__ == '__main__':
    topcases(10)
```

##### Output
```
Top 10 cities with most number of confirmed cases:
{'Date': '2020-05-05', 'City': 'Quezon City', 'Count': 1436}
{'Date': '2020-05-05', 'City': 'City of Cebu', 'Count': 920}
{'Date': '2020-05-05', 'City': 'City of Manila', 'Count': 730}
{'Date': '2020-05-05', 'City': 'City of Parañaque', 'Count': 494}
{'Date': '2020-05-05', 'City': 'City of Makati', 'Count': 460}
{'Date': '2020-05-05', 'City': 'City of Mandaluyong', 'Count': 404}
{'Date': '2020-05-05', 'City': 'City of Pasig', 'Count': 301}
{'Date': '2020-05-05', 'City': 'City of Taguig', 'Count': 278}
{'Date': '2020-05-05', 'City': 'City of San Juan', 'Count': 241}
{'Date': '2020-05-05', 'City': 'City of Caloocan', 'Count': 234}
```