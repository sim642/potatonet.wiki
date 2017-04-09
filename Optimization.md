### Performance statistics prior to optimizing
#### Apache JMeter test
We ran the same performance test as described in the [performance testing wiki page](https://github.com/sim642/potatonet/wiki/Performance-testing).

[![JMeter test results](./optimize-images/jmeter.png)](./optimize-images/jmeter.png)
<sup>Clicking on the image will enlarge it</sup>

These results will give us a comparison base when page loading speed and page size is concerned.

#### Information from browser's developer tools
##### Full refresh
Following two screenshots were fetched whilst doing a full page reload(Ctrl-F5). 
That means that nothing was fetched from cache. 
[![Full Reload 1](./optimize-images/ctrlf51.png)](./optimize-images/ctrf51.png)
<sup>Clicking on the image will enlarge it</sup>
[![Full Reload 2](./optimize-images/ctrlf52.png)](./optimize-images/ctrf52.png)
<sup>Clicking on the image will enlarge it</sup>

##### Normal refresh
Following two screenshots are from a normal page reload(F5). Some of the resources are fetched from cache(HTTP 304).
[![Normal Refresh 1](./optimize-images/f51.png)](./optimize-images/f51.png)
<sup>Clicking on the image will enlarge it</sup>
[![Normal Refresh 2](./optimize-images/f52.png)](./optimize-images/f52.png)
<sup>Clicking on the image will enlarge it</sup>

#### Google PageSpeed
Using the Google PageSpeed tool, we received the following suggestions:

[![Google Pagespeed](./optimize-images/pagespeed.png)](./optimize-images/pagespeed.png)

<sup>Clicking on the image will enlarge it</sup>

Google PageSpeed gave us the same suggestions for Desktop and Mobile environment. 

However, for desktop, the *Eliminate render-blocking JavaScript and CSS in above-the-fold content* suggestion was 
listed in the *Consider fixing* category instead.

### Optimizing

### Results