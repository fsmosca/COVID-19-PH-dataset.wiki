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
        if rank >= 10 - 1:
            break

if __name__ == '__main__':
    topcases(10)
```