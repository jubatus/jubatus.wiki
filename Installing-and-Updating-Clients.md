Each version of Jubatus is compatible with its corresponding version of Jubatus Client.
See [Client Compatibility and Documentation](Client Compatibility and Documentation) for the compatibility information.

If you need to install or upgrade Jubatus Client, please refer to the following guide.

### Python

* Install: `pip install jubatus`
* Install Specific Version: `pip install "jubatus==0.9.1"`
* Upgrade: `pip install --upgrade jubatus` 

### Ruby

* Install: `gem install jubatus`
* Install Specific Version: `gem install jubatus -v 0.9.1` 
* Upgrade: `gem update jubatus`

### Java

Set your build tools to use the Jubatus Maven repository and add a dependency to the specific version of `jubatus` artifact.
For example, if you are using Maven, the configuration can be written as follows:

```xml
<repositories>
  <repository>
    <id>jubat.us</id>
    <name>Jubatus Repository for Maven</name>
    <url>http://download.jubat.us/maven</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>us.jubat</groupId>
    <artifactId>jubatus</artifactId>
    <version>[0.9,)</version>
  </dependency>
</dependencies>
```

### C++

C++ clients are included in the Jubatus distribution.
You can also manually copy client header files of version `$VERSION` from `https://github.com/jubatus/jubatus/tree/$VERSION/jubatus/client` (e.g., [0.9.0](https://github.com/jubatus/jubatus/tree/0.9.0/jubatus/client)) to your project.
