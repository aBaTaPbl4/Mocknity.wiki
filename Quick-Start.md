Sorry for my english. It is very very very bad. So i'll be write only usage code, without long intro. One exception is my thanks to karolsojko, because this project is enhancement of project begun by him. So if you want to see the daddy of this version of Mocknity goto:
http://blog.karolsojko.com/index.php/2011/05/mocknity-auto-mocking-container-for-unity/#comment-1226

Mocknity - is Unity extension, for integration whith rhino mocks. Mocknity have unity like syntaxis.

**1) Usage:**


        _mocknity.RegisterDynamicMock<IFirstObject>();
        _mocknity.RegisterDynamicMock<ISecondObject>();
        var obj = _ioc.Resolve<ObjectWithDependencies>();
***



Result - object will be configured with mocks

**2) Configuring:**

  [TestClass]
  public class MocknityTests
  {
    IUnityContainer _ioc;
    MocknityContainerExtension _mocknity;
    MockRepository _mocks;

    [TestInitialize()]
    public void TestInitialize()
    {
        InitPrivateMembers(true);
    }

    private void InitPrivateMembers(bool mockUnregisteredInterfaces)
    {
        _ioc = new UnityContainer();
        _mocks = new MockRepository();
        _mocknity = new MocknityContainerExtension(_mocks, mockUnregisteredInterfaces);
        _ioc.AddExtension(_mocknity);        
    }
***


**3)Register Mocks Instances (like Unity.RegisterInstance):**


mocknity.RegisterStrictMock<IFirstObject>();
mocknity.RegisterPartialMock<IObjectWithDependencies, ObjectWithDependencies>();
mocknity.RegisterDynamicMock<ISecondObject>() or mocknity.RegisterDynamicMock<ObjectWithDependencies>();
mocknity.RegisterStub<IFirstObject>();
***



***


**4) Register Mock Types (Every Resolve call returns new mock instance) (Not Implemented yet)**

mocknity.RegisterStrictMockType<IFirstObject>();
***


**5) Register named instances or types link in unity (not implemented yet)**

**6) MockUnregisteredInterfaces option**
If this option is setted to true, mocknity will create the mock by default even if Interface was not registered neither in mocknity and unity.
By default dynamic mock will be created, but you can change that behaviour by calling

public void SetDefaultStrategy<T>()
***


But remember - when calling SetDefaultStrategy, all registration info will be removed. So call this method before starting configuring.
***


Example:

_mocknity.SetDefaultStrategy<StubRhinoMocksBuilderStrategy>()
_mocknity.SetDefaultStrategy<StrictRhinoMocksBuilderStrategy>()
_mocknity.SetDefaultStrategy<DynamicRhinoMocksBuilderStrategy>()

***
