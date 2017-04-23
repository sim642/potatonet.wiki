### Performance statistics prior to optimizing
#### Apache JMeter
We ran the same performance test as described in the [performance testing wiki page](https://github.com/sim642/potatonet/wiki/Performance-testing)
on the [feature-complete commit](https://github.com/sim642/potatonet/commit/cf645163f990b0912bcbc68a280f1b300f487c87) for two hours.

[![JMeter test results](./optimize-images/jmeter.png)](./optimize-images/jmeter.png)
<sup>Clicking on the image will enlarge it</sup>

These results will give us a comparison base when page loading speed and page size is concerned.

#### Information from browser's developer tools
##### Full refresh
Following two screenshots were fetched whilst doing a full page reload(Ctrl-F5) on the Feed view. 
That means that nothing was fetched from cache. 

[![Full Reload 1](./optimize-images/ctrlf51.png)](./optimize-images/ctrlf51.png)

[![Full Reload 2](./optimize-images/ctrlf52.png)](./optimize-images/ctrlf52.png)
<sup>Clicking on the images will enlarge the image</sup>

##### Normal refresh
Following two screenshots are from a normal page reload(F5) on the Feed view. Some of the resources are fetched from cache (HTTP 304).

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

Here is the aftermath of the previously mentioned optimizations. These result tests were done on [this commit](https://github.com/sim642/potatonet/commit/ec05b5e2af14ed76c90fce85786c3c35d0368e1a).
 
#### Google PageSpeed

[![Google Pagespeed](./optimize-images/googleaftermath.png)](./optimize-images/googleaftermath.png)

We decided that we will not do anything for the *Eliminate render-blocking JavaScript and CSS in above-the-fold content* suggestion.
The reason for this is that we'd prefer that the page's layout is set in the beginning of the page loading. 

We load the Bootstrap's CSS in the [`master` template's `<head>` element](https://github.com/sim642/potatonet/blob/phase-4/src/main/resources/templates/master.html#L15-L18).
If this CSS would be loaded after the content has loaded, the layout would suddenly change. Thus, to avoid this, we decided to ignore this suggestion.
All in all, ignoring this suggestion does not have a significant performance effect as well.

The Desktop tab in the previous Google PageSpeed screenshot will also display *Optimize images* suggestion, referring to the Google login button image.
However, in this case, it is indeed a false-positive as the compressed image is already 3.91 KB after the [optimizing commit](https://github.com/sim642/potatonet/commit/93c9dc32ace5981a2e70dac60bb2c28cab111c25).
It is not possible to noticeably reduce the size of the previously mentioned image without losing in quality.

#### Apache JMeter

After letting the same performance test run for two hours, we gathered the following results:

[![JMeter After Results](./optimize-images/perfjmeterafter.png)](./optimize-images/perfjmeterafter.png)
<sup>Clicking on the image will enlarge the image</sup>

From the previous screenshot, we can see that the average received content size is now roughly 8 times lower than it was prior to the optimization.
Due to that, average response time has improved by ~50 milliseconds.

#### Information from browser's developer tools
Following two images are taken from a full reload (Ctrl-F5). 
Due to smaller content size the performance has improved a little bit.

[![Full Reload 1](./optimize-images/ctrlf5after1.png)](./optimize-images/ctrlf5after1.png)

[![Full Reload 2](./optimize-images/ctrlf5after2.png)](./optimize-images/ctrlf5after2.png)
<sup>Clicking on the images will enlarge the image</sup>

Normal reload times remain roughly the same, since the elements are loaded from cache. 
Due to that, there is no noticeable difference.

[![Normal Refresh 1](./optimize-images/f5after1.png)](./optimize-images/f5after1.png)

[![Normal Refresh 2](./optimize-images/f5after2.png)](./optimize-images/f5after2.png)
<sup>Clicking on the images will enlarge the image</sup>