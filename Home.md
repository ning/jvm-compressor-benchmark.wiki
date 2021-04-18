# Overview

This project is focused on building a comprehensive benchmark for comparing the time and space efficiency of open source compression codecs on the JVM platform.
Codecs to include need to be accessible from Java (and thereby from any JVM language) via either pure Java interface or JNI; and need to support either basic block mode (byte array in, byte array out), or streaming code (InputStream in, OutputStream out).

Benchmark suite is based on [Japex framework](http://japex.java.net/).

In addition to the benchmark itself, we also provide access to a set of benchmark results, which can be used for an overview of the general performance patterns for standard test suites. It is recommended, however, to run the tests yourself since the results vary depending on the platform. In addition, to get a more accurate understanding of how results apply to your use case(s), the best thing to do is to collect a specific set of test data that reflects your usage, and run the tests using that data.

# Codecs included

Currently the following codecs are included in the distribution:

* [LZF](https://github.com/ning/compress) (block and streaming modes) - 0.9.8
* [QuickLZ](http://www.quicklz.com/) (block mode)
* Gzip: JDK, [JCraft](http://www.jcraft.com/jzlib/) (streaming mode)
* [Bzip2 from commons-compression](http://commons.apache.org/compress/) (streaming mode)
* Snappy:
    * [Snappy-Java](http://code.google.com/p/snappy-java/) (Java JNI wrapper over [native Snappy] (http://code.google.com/p/snappy/)) (block mode tested, streaming available) - 1.0.5
    * [Snappy by Iq80](https://github.com/dain/snappy) (Pure Java implementation) (block and streaming modes) - 0.3
* LZMA:
    * [LZMA by 7zip](http://www.7-zip.org/sdk.html) by 7zip (block mode)
        * note: due to API impedance, full buffering is done; so implementation is bit sub-optimal. However, since this is a slow algorithm/codec (relatively speaking), its effects should not be drastic.
    * [LZMA-java](https://github.com/jponge/lzma-java) (streaming)
        * note: since no faster than native version, not included in standard results
* [LZO-java](https://github.com/shevek/lzo-java) (streaming, may add block)
    * note: not the 'original' codec by Oberhumer, as it only has Java decompressor
* LZ4:
    * JNI-based [native LZ4](http://code.google.com/p/lz4/) (block mode) - 1.1.0
    * Pure java [lz4-java](https://github.com/jpountz/lz4-java) (block mode) - 1.1.0

Since there are two basic compression modes (block mode, streaming mode), there are either one or two tests per codec. In addition there may be other variations, such as "safe vs unsafe" operations (use of `sun.misc.Unsafe` or not).

Note that due to limitations in result readability as well as test runtime, not all combinations of all codecs are included in standard results.

In addition to the codecs included, we are aware of other JVM codecs that we can not yet support (due to API or licensing); as well as codecs for which a JVM-accessible version may be forthcoming.
These include

* [FastLZ](http://www.fastlz.org/): no Java version

# Getting involved

To access the source, just clone project: https://github.com/ning/jvm-compressor-benchmark

To participate in discussions of benchmark suite, results, and other things related to compression performance, please join our [discussion group](http://groups.google.com/group/jvm-compressor-benchmark)

## Test data sets

# Test data used

We have tried to make use of existing de-facto standard test suites, including:

* [Calgary corpus](http://corpus.canterbury.ac.nz/descriptions/#calgary): 18 test files from
* [Canterbury corpus](http://corpus.canterbury.ac.nz/descriptions/#cantrbry): 11 test files
* [Silesia](http://www.data-compression.info/Corpora/SilesiaCorpus/): 12 test files
* [Maximum Compression](http://www.maximumcompression.com): 10 test files -- typically "hard to compress" files
* [QuickLZ](http://www.quicklz.com/bench.html): 5 test files ("NotTheMusic.mp4" was left out as pathological case which skews decompress speed; and is already covered by samples in other data sets)

## Results

Here are some example results we have collected, to give an idea of what kind of performance to expect.
Tests were run as single-threaded test on 2.5 GHz mini-Mac.

Beyond data sets (implied by name), there are 3 sets of results:

* Compress tests compression speed
* Uncompress tests uncompression speed
* Rountrip tests compress-then-uncompress ("roundtrip") performance

so that you can choose kind of testing that is closest to your operation (since some systems only compress or uncompress data; whereas others do both)

NOTE: although the measurements have "TPS" in them, the actual unit for second bar is "MB/sec"; this is an annoying Japex issue. "Size %" is correct, and indicates that the other measurement is for relative size of compressed result compared to original file size.

### Calgary corpus

* Current results (2013/06) -- 2.5GHz mini-Mac, Java7
    * [Compress](http://ning.github.com/jvm-compressor-benchmark/results/calgary/compress-2013-06-06/index.html) / [Uncompress](http://ning.github.com/jvm-compressor-benchmark/results/calgary/uncompress-2013-06-07/index.html) / [Roundtrip](http://ning.github.com/jvm-compressor-benchmark/results/calgary/roundtrip-2013-06-06/index.html)
* Older
    * 2011/11: [Compress](http://ning.github.com/jvm-compressor-benchmark/results/calgary-compress-2011-11-24/index.html) / [Uncompress](http://ning.github.com/jvm-compressor-benchmark/results/calgary-uncompress-2011-11-24/index.html) / [Roundtrip](http://ning.github.com/jvm-compressor-benchmark/results/calgary-roundtrip-2011-11-24/index.html)

### Canterbury corpus

* Current results (2013/06) -- 2.5GHz mini-Mac, Java7
    * [Compress](http://ning.github.com/jvm-compressor-benchmark/results/canterbury/compress-2013-06-07/index.html) / [Uncompress](http://ning.github.com/jvm-compressor-benchmark/results/canterbury/uncompress-2013-06-07/index.html) / [Roundtrip](http://ning.github.com/jvm-compressor-benchmark/results/canterbury/roundtrip-2013-06-08/index.html)
* Older
    * 2011/11: [Compress](http://ning.github.com/jvm-compressor-benchmark/results/canterbury-compress-2011-11-24/index.html) / [Uncompress](http://ning.github.com/jvm-compressor-benchmark/results/canterbury-uncompress-2011-11-24/index.html) / [Roundtrip](http://ning.github.com/jvm-compressor-benchmark/results/canterbury-roundtrip-2011-11-24/index.html)

### Silesia

* Current results (2013/06) -- 2.5GHz mini-Mac, Java7
    * [Compress](http://ning.github.com/jvm-compressor-benchmark/results/silesia/compress-2013-06-09/index.html) / [Uncompress](http://ning.github.com/jvm-compressor-benchmark/results/silesia/uncompress-2013-06-09/index.html) / [Roundtrip](http://ning.github.com/jvm-compressor-benchmark/results/silesia/roundtrip-2013-06-09/index.html)

### Maximum Compress

* Current results (2013/06) -- 2.5GHz mini-Mac, Java7
    * [Compress](http://ning.github.com/jvm-compressor-benchmark/results/maxcomp/compress-2013-06-08/index.html) / [Uncompress](http://ning.github.com/jvm-compressor-benchmark/results/maxcomp/uncompress-2013-06-08/index.html) / [Roundtrip](http://ning.github.com/jvm-compressor-benchmark/results/maxcomp/roundtrip-2013-06-08/index.html)
* Older
    * 2011-11: [Compress](http://ning.github.com/jvm-compressor-benchmark/results/maxcomp-compress-2011-11-24/index.html) / [Uncompress](http://ning.github.com/jvm-compressor-benchmark/results/maxcomp-uncompress-2011-11-24/index.html) / [Roundtrip](http://ning.github.com/jvm-compressor-benchmark/results/maxcomp-roundtrip-2011-11-24/index.html)

### QuickLZ

* Current results (2013/06) -- 2.5GHz mini-Mac, Java7
    * [Compress](http://ning.github.com/jvm-compressor-benchmark/results/quicklz/compress-2013-06-08/index.html) / [Uncompress](http://ning.github.com/jvm-compressor-benchmark/results/quicklz/uncompress-2013-06-08/index.html) / [Roundtrip](http://ning.github.com/jvm-compressor-benchmark/results/quicklz/roundtrip-2013-06-08/index.html)
* Older
    * 2011-11: [Compress](http://ning.github.com/jvm-compressor-benchmark/results/quicklz-compress-2011-11-24/index.html) / [Uncompress](http://ning.github.com/jvm-compressor-benchmark/results/quicklz-uncompress-2011-11-24/index.html) / [Roundtrip](http://ning.github.com/jvm-compressor-benchmark/results/quicklz-roundtrip-2011-11-24/index.html)