## What makes a good alert?

* Stop using emails
  * Immediate action required: Send sms, page duty
  * Just awareness needed: Slack
  * Record for diagnostic purposes: Write to log
* Write runbooks
* Arbitrary static thresholds aren't the only way: If I just have an alert "free disk space is under %10" then I'll miss a disc filling up quickly from 11% to 90% in an hour. I need sth like "disk usage has grown 50% overnight". Check out moving avgs, confidence bands, std deviation in Graphite
* Delete and tune alerts: Prevent alert fatigue
* Use maintenance periods
* Attempt self-healing first: Let your monitoring system execute a script instead of notifying someone

## Incident Management

* Incident Commander: Makes decisions. No communication, no investigation, no remediation. Just oversee-supervise the investigation. On call person adopts this role at first, then it may be delegated to someone. 
* Scribe: Write down who's saying what and when, decisions being made. What follow-up items are defined
* Communication Liaison: Communicates status updates to stakeholders
* Subject Matter Experts

[https://response.pagerduty.com/](https://response.pagerduty.com/)

### Wrap Up

* Don't use email as alerts. Emails are just for informing people
* Use maintenance periods
* Write runbooks in order to define how to behave in case of an incident
* Attempt automated healing before waking up someone

## Statistics

* Don't use nagios directly for threshold checking against host resource values, but against a metric stored in a TSDB
* collectd ile metrikleri toplayip tsdb'ye yazilabilir.

### Median

Tam ortadaki deger.
30K kazanan 10 calisanin ortalamasi 30K, mediani da 30K olur fakat 1 tanesi 500K kazanmaya baslarsa ortalama 77K olur, median ise ayni kalir.

### Percentile

Guzel fakat bir miktar veriyi eleyerek hesaplandigini unutmamak gerek. Ornegin 95th percentile dedigimizde %5'lik tepe degerleri atmis oluyoruz. Benzer sebepten percentile'larin ortalamasi olamaz; 1 haftalik 95th percentilelari alip 7ye bolmek gibi. Onun yerine tum haftanin degerlerini alip, %5 tepe degerleri eleyip 95th percentile hesaplamak gerek.

### Std Deviation

Sadece normal distribution'larda gecerli

# Monitoring The Business

KPI: Key Performance Indicator

## Yelp

* Searches performed
* Reviews placed
* User signups
* Active Users
* Ads purchased
* Reviews responses placed

## Reddit

* Users currently on the site>>>Users currently on the site
* User logins>>>>>>>>>>>>>>>>>>>Login failures, latency
* Comments posted>>>>>>>>>>>>>>>Comment submission failures, submission latency
* Threads submitted>>>>>>>>>>>>>Thread submission failures, submission latency
* Votes cast>>>>>>>>>>>>>>>>>>>>Vote failures, vote latency
* Private messages sent>>>>>>>>>Msg failures, latency
* Ads purchased>>>>>>>>>>>>>>>>>Purchase failure, latency

Basarili olanlar yerine, basarisiz olanlarin oranini tutmak daha akillica. Latency'yi tutmak da gelecekte olusacak sorunlarin habercisi

Monitoring, uygulamaya sonradan eklenecek bir sey degil, bunun icin bir tasarima sahip olmak gerek. Ihtiyac duyulan metrigi uygulama disariya acamiyorsa, koda girip yapmak gerek.

## Kimden Business KPI toplanabilir?

Product Manager, Managers of SW Eng. Teams, Senior SW Eng., 

Ne sorabiliriz?

* Sirkette yeni oldugumu varsayarak, uygulamanin calisir halde oldugunu nasil anlayabilirim? Neyi kontrol edersin, nasil davranmalidir?
* Uygulaman icin hangi KPI'lari takip ediyorsun? Neden o KPI'lar? Bize ne anlatirlar?

# Frontend Monitoring

Amac, ayakta kalmayi degil hizli yuklenmeyi gozlemlemek. 

Amazon'a gore her 100ms'lik sayfa yuklenme hizlanmasi geliri %1 arttiriyor.

Aberdeen'e gore 5.1sn'ye ulasan yuklenme zamanlari olan siteler sikinti yasiyor kullanici acisindan. Sweet spot: 2sn

4sn'nin altinda kalirsan harika. Amazon 2017 prime day'de 2.4 sn yapmis tum gun ortalamasi olarak. 

## Onemli Mertikler

* navigationStart: When the page request is made by the browser
* domLoading: When the DOM has been compiled and begins loading
* domInteractive: When the page is deemed to be usable, but not necessarily finished loading
* domContentLoaded: When all scripts have been executed 
* domComplete: When the page has finished loading everything (HTML, CSS and JS)

[WebPageTest](https://www.webpagetest.org)'i onermis.

[WebPageTest Private Instance'lar](https://github.com/WPO-Foundation/webpagetest-docs/blob/master/user/Private%20Instances/README.md) ile her MR'in etkisini olcebilecegimizden bahsetmis. 

# Application Monitoring

Etsy'nin gelistirdigi StatsD'yi onermis https://codeascraft.com/2011/02/15/measure-anything-measure-everything/ . StatsD graphite backend kullanmak uzere tasarlanmis, metric isimleri noktali (my.cool.metric)

StatsD client kullanarak bir python uygulamasinda log yazar gibi, metrik gonderilebilecegini orneklemis:
`statsd_client.incr('app.login.attempts')`

`login_timer=statsd_client.timer('app.login.time')`
`login_timer.start()`
.
.
.
`login_timer.stop()`
`login_timer.send()`

ile de timer kullanimini anlatmis