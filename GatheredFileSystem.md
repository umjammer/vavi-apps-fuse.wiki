# Gathered FileSystem ([gatheredfs](https://github.com/umjammer/vavi-apps-fuse/tree/master/vavi-nio-file-gathered/src/main/java/vavi/nio/file/gathered))

Gathering any kind of storages into one filesystem!

## Image

```
gatheredfs +
           +- googledrive1
           +- googledrive2
           +- onedrive
           +- dropbpx
           +- box
           +- archive
           +- cyberduck
           +- googleplaymusic
           +- commons-vfs2
           :
```

## NameMap

some application (like [iBunko](http://ibunko.jp/ibunkohd/)) cannot deal directory name like `foo.com`. NameMap is able to remap a name like
`foo.com` to `foo_com` for example.

NameMap is specified as a Map argument of `Filesystems.newFileSystem(URI,Map)` using key `GatheredFileSystemProvider.ENV_NAME_MAP`

[sample](https://github.com/umjammer/vavi-apps-fuse/tree/master/vavi-nio-file-gathered/src/test/java/vavi/nio/file/gathered/GatheredFileSystemProviderTest.java#L72)