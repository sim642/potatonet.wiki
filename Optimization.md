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
[![Full Reload 1](./optimize-images/ctrlf51.png)](./optimize-images/ctrlf51.png)

[![Full Reload 2](./optimize-images/ctrlf52.png)](./optimize-images/ctrlf52.png)
<sup>Clicking on the images will enlarge the image</sup>

##### Normal refresh
Following two screenshots are from a normal page reload(F5). Some of the resources are fetched from cache(HTTP 304).
[![Normal Refresh 1](./optimize-images/f51.png)](./optimize-images/f51.png)

[![Normal Refresh 2](./optimize-images/f52.png)](./optimize-images/f52.png)
<sup>Clicking on the images will enlarge the image</sup>

#### Google PageSpeed
Using the Google PageSpeed tool, we received the following suggestions:

[![Google Pagespeed](./optimize-images/pagespeed.png)](./optimize-images/pagespeed.png)

Google PageSpeed gave us the same suggestions for Desktop and Mobile environment. 

However, for desktop, the *Eliminate render-blocking JavaScript and CSS in above-the-fold content* suggestion was 
listed in the *Consider fixing* category instead.

### Optimizing
The improve performance we took the following steps:
- Enabled [compressing HTTP responses](https://github.com/sim642/potatonet/commit/25001957f9a6c628ca1f3997966476b9469b9151).
- [Compressed the Google login button image](https://github.com/sim642/potatonet/commit/93c9dc32ace5981a2e70dac60bb2c28cab111c25) with [Zopfli](https://github.com/google/zopfli). Rest of the images were already compressed with Zopfli.
- [Minify static resource files](https://github.com/sim642/potatonet/commit/ec05b5e2af14ed76c90fce85786c3c35d0368e1a) upon build.
- Bought a really large cluster in AWS <sub><sup><sub>Just kidding, we're just poor students with no moni :(</sub></sup></sub>

### Results

