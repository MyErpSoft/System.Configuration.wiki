## 概念
与.net的Assembly设计类似，本配置系统也实现了这套机制，我们称为Package，用于加载不同文件中的配置文件，以便实现大型的配置定义。

在配置系统中，Package是存储配置对象的容器，就像.net将所有定义的Type存储在assembly中一样，而Package被存放到仓库(Repository)中，形成 Repository > Package > Object 这三层结构。

Package在文件系统中有两种存储形式，如果是开发阶段，一个文件夹就是一个Package，配置对象存储在文件夹的dcxml文件中，而文件夹名字就是Package的名字，例如，在c:\test目录下，我们建立了testPackage目录，在此目录下存储了basictest.dcxml，那么，我们就认为testPackage目录就是一个Package，而此目录下的所有dcxml文件都是此Package的内容。注意，仅直接目录下的文件，不包括子目录。
* c:\
  * test
    * testPackage
      * basictest.dcxml

如果是生产环节，配置系统支持二进制格式的Package文件，以.dc为文件后缀，单个文件就是一个Package，文件名就是Package的名字。在上面的例子中，你可以认为我们将testPackage中的所有dcxml文件打包成单个文件testPackage.dc并存放到test目录中。

这种.dc的文件更小，性能更好，但缺点是不能直接查看和修改。

注意：Package的名称是不区分大小写的。

## 最佳实践

如果你现在使用这套配置系统开发一个小型的ERP软件，假设名字叫myErp，那么建议建立一个myErp的目录，作为仓库的存储。 然后在myErp中你会包含很多的模块，例如Customer、Accounts等等，那么这就是一个Package，看起来像这样：

* myErp
  * Customer
    * form1.dcxml
    * form2.dcxml
    * list.dcxml
  * Accounts
    * form1.dcxml
    * list.dcxml
  * ...

Customer下面存放与Customer有关的各种表单、列表等配置。

如果你希望有更复杂的二次开发需求，请参见[[差量|Difference]]