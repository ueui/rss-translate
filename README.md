# rss-translate

rss translate any to any

![](https://github.com/ueui/rss-translate/workflows/circle_translate/badge.svg)
![](https://github.com/ueui/rss-translate/workflows/Deploy/badge.svg)

you can edit [test.ini](https://github.com/ueui/rss-translate/edit/main/test.ini) to add orginal rss url. [help](https://github.com/ueui/rss/issues/2)

next find the translated link in [https://talengu.github.io/rss-translate/](https://talengu.github.io/rss-translate/)

## 20230814 update
- support proxy mode. you can set `action = "proxy"` in test.ini like [source010](https://github.com/ueui/rss-translate/blob/f6648c5262f4fa0926310dbe43fff820bf727ac7/test.ini#L67).
 Proxy mode does not translate the rss, and directly show the original rss.

## 20230702 update 
- use [main2.py](https://github.com/ueui/rss-translate/blob/main/main2.py) in [circle_translate.yml](https://github.com/ueui/rss-translate/blob/aeb61bc36eb1a22fd003677b5209291cf7cb4a87/.github/workflows/circle_translate.yml#L38)
- atom is bad now base on an atom paraser to find. NOW SUPPORT
        use [feedparser](https://pythonhosted.org/feedparser/)
- fix google translate limit . NOW SUPPORT

## rss translate links

 - source001 [https://hnrss.org/newest?count=50&points=100](https://hnrss.org/newest?count=50&points=100) -> [Hacker News Newest](rss/Hacker%20News%20Newest)
 - source002 [https://news.google.com/rss/search?hl=ja&gl=JP&ceid=JP:ja&q=ママ活](https://news.google.com/rss/search?hl=ja&gl=JP&ceid=JP:ja&q=ママ活) -> [Google_ニュース_ママ活](rss/Google_%E3%83%8B%E3%83%A5%E3%83%BC%E3%82%B9_%E3%83%9E%E3%83%9E%E6%B4%BB)
 - source003 [https://content.apa.org/journals/apl.rss](https://content.apa.org/journals/apl.rss) -> [Journal of Applied Psychology](rss/Journal%20of%20Applied%20Psychology)
 - source004 [https://politepaul.com/fd/PReP6Xxf461B.xml](https://politepaul.com/fd/PReP6Xxf461B.xml) -> [NATURE BRIEFING](rss/NATURE%20BRIEFING)
 - source005 [https://www.usgs.gov/news/national-news-release/feed](https://www.usgs.gov/news/national-news-release/feed) -> [National News Releases US Geological Survey](rss/National%20News%20Releases%20US%20Geological%20Survey)
 - source006 [https://gamerpower.com/rss/games](https://gamerpower.com/rss/games) -> [GamerPower Giveaways](rss/GamerPower%20Giveaways)
 - source007 [https://siftrss.com/f/LbvpaQbPYJQ](https://siftrss.com/f/LbvpaQbPYJQ) -> [Celebrity Legal & Lawsuits](rss/Celebrity%20Legal%20%26%20Lawsuits)
 - source008 [https://fortune.com/feed/fortune-feeds/?id=3230629](https://fortune.com/feed/fortune-feeds/?id=3230629) -> [Tech News Fortune](rss/Tech%20News%20Fortune)
 - source009 [https://www.smithsonianmag.com/rss/smart-news/](https://www.smithsonianmag.com/rss/smart-news/) -> [Smithsonianmag Smart News](rss/Smithsonianmag%20Smart%20News)
 - source010 [https://politepaul.com/fd/dtDF30237DhP.xml](https://politepaul.com/fd/dtDF30237DhP.xml) -> [Lifeboat News The Blog Safeguarding Humanity](rss/Lifeboat%20News%20The%20Blog%20Safeguarding%20Humanity)
 - source011 [https://www.sciencedaily.com/rss/top.xml](https://www.sciencedaily.com/rss/top.xml) -> [sciencedaily top](rss/sciencedaily%20top)
 - source012 [http://feeds.nature.com/nature/rss/current](http://feeds.nature.com/nature/rss/current) -> [Nature](rss/Nature)
