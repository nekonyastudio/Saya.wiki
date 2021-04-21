# 审计功能说明

## 安装Nuget

首先，安装Nuget包：

``` bash
dotnet add package Saya.Web.EntityFramework.Auditing --version 1.0.0
```

## 审计实体

审计实体写法如下：

``` csharp
/// <summary>
/// 测试用实体
/// </summary>
public class Cat: AuditedEntityWithUserID<Guid , int>
{
    [Required]
    public string Name { get; set; }

}
```

其继承了`AuditedEntityWithUserID<,>`泛型基类，两个泛型参数分别代表当前实体的主键类型，和审计时标注用户ID的类型，

如案例中，实体的组件是`Guid`, 而审计信息中的用户ID将以`int`类型记录。

<br>

此外，我们还可以通过`AuditedEntityWithUserID<int>`这样的形式不指定实体的主键，转而让我们自己在实体类中定义主键。

<br>

此外，如果我们的用户ID类型是`string`的话，我们也可以省略掉后面的泛型部分，改为继承自泛型类`AuditedEntity<Guid>`（指定主键）或非泛型`AuditedEntity`（不指定主键）

<br>

## 自动审计

### DbContext

我们需要在数据库上下文（DbContext）中进行一些操作以启用自动审计功能，

#### 审计数据集

在数据库上下文中编写一个审计数据集

``` csharp
/// <summary>
/// 审计记录数据集
/// </summary>
public DbSet<AuditRecord<int>> AuditRecords { get; set; }
```

其中`AuditRecord<>`位于命名空间`Saya.Web.EntityFramework.Auditing.Entities`

#### 重写 SaveChangesAsync

接下来，我们要在数据库上下文中重写父类的`SaveChangesAsync`方法如下:

``` csharp
public override async Task<int> SaveChangesAsync(bool acceptAllChangesOnSuccess, CancellationToken cancellationToken = default)
{
    //自动审计功能
    var auditEntries = this.OnBeforeSaveChanges<int>(this.AuditRecords);
    var result = await base.SaveChangesAsync(acceptAllChangesOnSuccess, cancellationToken);
    await this.OnAfterSaveChanges<int>(this.AuditRecords, auditEntries);
    return result;
}
```

上面这段用到了几个扩展方法，需要引用命名空间`Saya.Web.EntityFramework.Auditing`.

<br>

### 写数据

接下来我们添加数据的时候，需要记录“创建者”或者“修改者”的ID信息。

``` csharp
//添加数据
context.Cats.Add(new Entities.Cat
{
    Name = "巧克力",
    CreatorId = 1001 //需要指定创建者ID
});
context.Cats.Add(new Entities.Cat
{
    Name = "香草",
    CreatorId = 1001 //需要指定创建者ID
});
await context.SaveChangesAsync();

//修改
var cat_2 = await context.Cats.FirstAsync(neko => neko.Name.Equals("香草"));
cat_2.Name = "バニラ";
cat_2.LastModifierId = 1002;//指定修改者ID
await context.SaveChangesAsync();
```

于是这时候，所有审计信息将会自动记录到我们之前定义的`AuditRecords `数据集中

<br>

详情参考测试用例：https://github.com/nekonyastudio/Saya/tree/master/EFCore/Tests/Saya.Web.EntityFramework.Auditing.Tests
