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

## Loglama

Cok fazla log basmak network ya da diski doygunluga ulastirabilir. Uygulama, log basmaktan kendi isini duzgun yapamaz hale gelebilir. 

Dogrudan networke basmak yerine diskte biriktirip bunun icin ozellesmis bir yazilimin belirli araliklarla loglari baska bir yere gondermesini oneriyor. Log gonderme isi uygulama icin async hale geldiginden kaynak tasarrufu saglanmis oluyor. 

**Serverless** icin statsd'yi onermis. Ya da platformlarin kendi cozumlerini

# Server Monitoring

## Disk

/proc/diskstats tan gelir. 

`iostat -x`

* Burada **iowait** onemli. CPU'nun diski beklerken ne kadar idle kaldigini gosterir.
* await: Isteklerin disk tarafindan kac ms'de gerceklestirdiginin ort'si.
* %util: level of usage saturation ofthe disk. %100'un altinda tutmak istersin.
* sadece `iostat` gecersen tps degerini de verir

## Load (evernote'a daha duzgununu yazmistim)

is a measurement of how many processes are waiting to be served by the CPU

http://www.brendangregg.com/blog/2017-08-08/linux-load-averages.html
Linux'teki load'un arka planini anlatiyor
Diger sistemlerde load sadece calisan ve cpu bekleyen processler ile ilgili bilgi verirken, linux'te disk bekleyen process'lerin de hesaba katildigindan bahsediyor
"These system load averages count the number of threads working and waiting to work"
Load degeri cpu isteyen processlerin sayisi anlamina geliyor ve bunun cpu sayisina bolunmesi ile cikan sayi 1 ise tam doygunluga ulasmis demek sistem. Fakat bazi sistemler bu oran 2 iken bile zorlaniyor oldugu halde bazilari daha yuksek rakamlarda bile iyi calisabiliyor. Bu yuzden tek basina yeterli bir metrik degil
Sunlari da kullanmayi onermis:
* per-CPU utilization: eg, using mpstat -P ALL 1
* per-process CPU utilization: eg, top, pidstat 1, etc.
* per-thread run queue (scheduler) latency: eg, in /proc/PID/schedstats, delaystats, perf sched
* CPU run queue latency: eg, in /proc/schedstat, perf sched, my runqlat bcc tool.
* CPU run queue length: eg, using vmstat 1 and the 'r' column, or my runqlen bcc tool.

The first two are utilization metrics, the last three are saturation metrics. Utilization metrics are useful for workload characterization, and saturation metrics useful for identifying a performance problem. The best CPU saturation metrics are measures of run queue (or scheduler) latency: the time a task/thread was in a runnable state, but had to wait its turn. These allow you to calculate the magnitude of a performance problem, eg, the percent of time a thread spent in scheduler latency. Measuring the run queue length instead can suggest that there is a problem, but it's more difficult to estimate the magnitude.

The schedstats facility was made a kernel tunable in Linux 4.6 (sysctl kernel.sched_schedstats) and changed to be off by default. Delay accounting exposes the same scheduler latency metric, which is in cpustat and I just suggested adding it to htop too, as that would make it easier for people to use. Easier than, say, scraping the wait-time (scheduler latency) metric from the (undocumented) /proc/sched_debug output:
ekran goruntusu

Apart from CPU metrics, you can also look for utilization and saturation metrics for disk devices. I focus on such metrics in the USE method, and have a Linux checklist of these.

Su sekilde bitirmis:
In 1993, a Linux engineer found a nonintuitive case with load averages, and with a three-line patch changed them forever from "CPU load averages" to what one might call "system load averages." His change included tasks in the uninterruptible state, so that load averages reflected demand for disk resources and not just CPUs. These system load averages count the number of threads working and waiting to work, and are summarized as a triplet of exponentially-damped moving sum averages that use 1, 5, and 15 minutes as constants in an equation. This triplet of numbers lets you see if load is increasing or decreasing, and their greatest value may be for relative comparisons with themselves.
The use of the uninterruptible state has since grown in the Linux kernel, and nowadays includes uninterruptible lock primitives. If the load average is a measure of demand in terms of running and waiting threads (and not strictly threads wanting hardware resources), then they are still working the way we want them to.

** Yazar demis ki; "relying on the load metric for anythong is a waste of time" **

### KeepAlive - Persistent Connections

* Apache'de keepalive icin default 15 secs, Nginx'te 75 secs timeout var
* Tarayicilarda da persistent connectino ayarlari var kendi timeout degerleri ile

## Monitoring Scheduled Jobs

* `run-backup.sh 2>&1 backup.log || echo "job failed" > backup.log` devaminda splunk ile bu logu takip+alert
* Dead man's switch kullanilabilir. Ornek: https://github.com/andmos/Scripts/blob/master/dmswitch.sh

## Logging

Syslog ile UDP yerine TCP kullanmayi oneriyor. UDP'de gonderildi mi kontrolu olmadigi icin son nefesini verirken bile log gonderebilir fakat bizim amacimiz son nefesini verme noktasina gelmeden sorunu tespit etmek. TCP'nin avantajlari ise:

* Log mesaji kaybetmezsin
* syslog encryption is a no-brainer

# Security Monitoring

* **auditd** kullanilabilir
* sudo kullanimlari, dosyaya kimin ne zaman eristigi, auth denemeleri gibi seyleri loglar
* /var/log/audit/audit.log

# Example Runbook

## Demo App

Demo app'in ne oldugundan bahsedilir. Ornegin "Demo App bir rails blog uygulamasidir. Ana bilesenleri kullanici ve gonderilerin tutuldugu db tabanli kullanici ve gonderi sistemleridir"

## Metadata

Codebase sirket ici git'te tutulur ve ismi demo-app'dir.

Servis sahibi John Doe'dir

## Escalation Procedure

Service Owner herhangi bir acil durumda ilk temasa gecilecek kisi olmak istemistir.

## External Dependencies

Dis bagimlilik yoktur

## Internal Dependencies

Postgresql db running on an RDS instance located at rds-xyz.com

## Tech Stack

* Rails 4.x
* Postgresql (aws rds)

## Metrics and Logs

Uygulama, su metrikleri yayinlar:

* User login(count)
* User logout(count)
* Post create and delete (count)
* Comment create and delete (count)
* Post create and delete time (timer)
* User signup time (timer)
* User login time (timer)
* User logout time (timer)

Uygulama su loglari basar:

* User sign with user id, status (success/fail), and IP addr
* Post create with user id, status (success/fail), and IP addr
* Comment create with user id, status (success/fail), and IP addr

## Alerts

* **User signin failure rate**: 5dk periyotlarda %5 uzerine cikarsa alarm. Potansiyel sebepler, hatali bir deploy ya da brute force attak olabilir
* **User login time too high**: Login 1sn'den fazla suruyorsa alarm. Postgre'de bir sorun olabilir ya da hatali surum.
* **Post create time too high**
* **Comment create time too high** 