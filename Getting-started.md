# Table of content

* [Table of content](https://github.com/ws-cxf-ext/ws-cxf-ext/wiki/Getting-started#table-of-content)
* [Installation with maven](https://github.com/ws-cxf-ext/ws-cxf-ext/wiki/Getting-started#installation-with-maven)
    + [Maven repository](https://github.com/ws-cxf-ext/ws-cxf-ext/wiki/Getting-started#maven-repository)
    + [Maven dependency](https://github.com/ws-cxf-ext/ws-cxf-ext/wiki/Getting-started#maven-dependency)
* [How to use](https://github.com/ws-cxf-ext/ws-cxf-ext/wiki/Getting-started#how-to-use)

# Installation with maven

## Maven repository

```xml
<repository>
    <id>ws-cxf-ext-mvn-repo</id>
    <url>https://raw.github.com/jeasyrules/jeasyrules-core/mvn-repo/</url>
    <snapshots>
        <enabled>true</enabled>
        <updatePolicy>always</updatePolicy>
    </snapshots>
</repository>
```

## Maven dependency

```xml
<dependency>
    <groupId>ws-cxf-ext</groupId>
    <artifactId>ws-cxf-ext</artifactId>
    <version>${ws-cxf-ext.version}</version>
</dependency>
```

# How to use