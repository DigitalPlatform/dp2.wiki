
## .NET Framework 形式的 Project

1) 打开 Windows 命令提示符，进入到 Project 所在目录。这个目录里面应该有 ?.csproject 文件存在

2) 执行 nuget spec 命令。会自动创建一个 ?.nuspec 文件

3) 用记事本打开这个 ?.nuspec 文件，略作编辑修改：

修改前是这个样子的：
```
<?xml version="1.0"?>
<package >
  <metadata>
    <id>$id$</id>
    <version>$version$</version>
    <title>$title$</title>
    <authors>$author$</authors>
    <owners>$author$</owners>
    <licenseUrl>http://LICENSE_URL_HERE_OR_DELETE_THIS_LINE</licenseUrl>
    <projectUrl>http://PROJECT_URL_HERE_OR_DELETE_THIS_LINE</projectUrl>
    <iconUrl>http://ICON_URL_HERE_OR_DELETE_THIS_LINE</iconUrl>
    <requireLicenseAcceptance>false</requireLicenseAcceptance>
    <description>$description$</description>
    <releaseNotes>Summary of changes made in this release of the package.</releaseNotes>
    <copyright>Copyright 2018</copyright>
    <tags>Tag1 Tag2</tags>
  </metadata>
</package>
```

修改后是这个样子：
```

<?xml version="1.0"?>
<package >
  <metadata>
    <id>$id$</id>
    <version>$version$</version>
    <title>$title$</title>
    <authors>$author$</authors>
    <owners>$author$</owners>
    <licenseUrl>https://github.com/DigitalPlatform/chord/blob/master/LICENSE</licenseUrl>
    <projectUrl>https://github.com/DigitalPlatform/chord</projectUrl>
    <requireLicenseAcceptance>false</requireLicenseAcceptance>
    <description>$description$</description>
    <releaseNotes>First version release of the package.</releaseNotes>
    <copyright>Copyright 2018</copyright>
    <tags>DigitalPlatform MARC chord ILS</tags>
  </metadata>
</package>
```

具体来说，就是修改兑现了 licenseUrl 和 projectUrl 元素的内容；删除了 iconUrl 元素；修改了 releaseNotes 和 tags 元素内容。注意 releaseNotes 元素可以写一些关于最新改进的文字介绍。
