DingoFS-TestSuites
===

Test suites which all in docker for testing dingofs, it's easy to use.

Table of Contents
---

* [POSIX]()
    * [pjdfstest](#pjdfstest)
    * [kernel compile](#kenerl-compile)
    * [dynamo compile](#dynamo-compile)
* [Key Features](#key-features)
    * [quota](#quota)
    * [disk cache](#disk-cache)
    * [cache group](#cache-group)
* [CST](#cst)
    * [24/7](#24/7)
* [Scale](#scale)
    * [10 billon files](#10-billon-files)
* [Performance]()
    * [fio](#fio)
    * [vdbench](#vdbench)
    * [elbencho](#elbencho)
    * [mdtest](#mdtest)
* [AI](#ai)
    * [model loading](#model-loading)
    * [save checkpoint](#)
* [Others](#others)
    * [branch converage](#)

```bash
* [PASS] pjdfstest
* [PASS] kernel comile
* [PASS] Quota
    * [1/25] [PASS] quota_test1
    * [2/25] [PASS] quota_test1
    * [3/25] [PASS] quota_test1
    * ...
* [PASS] Quota
```

## POSIX

### pjdfstest

```bash
$ docker run -v ~/myfs:/dingofs dingofstest/pjdfstest:v1.0
```

If all case passed, you will get "PASS" promat.

### kenerl compile


```bash
$ docker run -v ~/myfs:/dingofs dingofstest/kernel_compile:v1.0
```

### dynamo compile

```bash
$ docker run -v ~/myfs:/dingofs dingofstest/dynamo_compile:v1.0
```

## Performance

### fio

Big file sequence write:

```bash

```

Big file sequence read:

```bash
```


### quota

```bash

# 名字：quota_rename_dir

docker run --only=quota_rename_dir


```




