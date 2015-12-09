By default the namer will create names for the approved and received files that are adjacent to your test source file.

So, if you have a test file called

`C:\project\tests\MyTest.cs`

With a test method called `MyTest.Test1`, you can expect the following names to be generated:

`C:\project\tests\MyTest.Test1.approved.txt`
`C:\project\tests\MyTest.Test1.received.txt`

However, you have to option to place all the approval related files in a sub directory.  Do this by applying the `UseApprovalSubdirectoryAttribute` to your test method, class, or assembly:

```csharp
[Test]
[UseApprovalSubdirectory("Foo")]
public void TestSourcePath()
{
    Approvals.Verify(true);
}
```

With this attribute, your paths will include `Foo`:

`C:\project\tests\Foo\MyTest.Test1.approved.txt`
`C:\project\tests\Foo\MyTest.Test1.received.txt`
