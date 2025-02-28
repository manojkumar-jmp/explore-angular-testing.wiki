Welcome to the explore-angular-testing wiki!

![image](https://github.com/user-attachments/assets/388ee4ec-497a-4c6b-83a0-86e2b51c0da1)

![image](https://github.com/user-attachments/assets/9b26c967-71ca-4114-b4cf-213a77ed6052)

![image](https://github.com/user-attachments/assets/75a2e6d3-649f-40a3-aec8-42d71665616a)

![image](https://github.com/user-attachments/assets/71760082-3bb4-4c35-a535-f71ba95cddca)

![image](https://github.com/user-attachments/assets/578dbacb-8a0a-42c2-8efd-35ee5b644847)

![image](https://github.com/user-attachments/assets/e6cdb887-c3df-4397-8b80-b181b91182d3)

![image](https://github.com/user-attachments/assets/9924f5e3-450b-4ac3-8375-9689dc9227a6)

![image](https://github.com/user-attachments/assets/3841c94b-3e0c-4e72-b6f4-cb505bded62d)

![image](https://github.com/user-attachments/assets/e9d97a6b-7e54-486d-83b3-8af0f61a0d43)

![image](https://github.com/user-attachments/assets/66b693ea-a8c1-4f0d-b455-65f178a4099b)

![image](https://github.com/user-attachments/assets/69b9f844-e75d-4364-9364-03938bf17a36)

![image](https://github.com/user-attachments/assets/82f1ab96-6553-45a5-9ed1-5dde7ae5708c)

![image](https://github.com/user-attachments/assets/36689bc5-158a-446e-8736-36fb0b2d7a70)

![image](https://github.com/user-attachments/assets/803ef95a-e59c-46d1-9ea5-4bd88ecd405a)

![image](https://github.com/user-attachments/assets/f867c037-dece-4d0d-a6c0-646d8c9f6da7)

![image](https://github.com/user-attachments/assets/e38ccfd4-be06-4948-be53-f15edcbd9405)

![image](https://github.com/user-attachments/assets/32b92c38-0c92-4a99-b222-be480310cadc)

![image](https://github.com/user-attachments/assets/cdb99ff7-9bcd-4f9d-ae79-63bdcecc06a4)

![image](https://github.com/user-attachments/assets/4acdd9d1-8974-4d12-9dd6-b6e8aac2ce6f)

![image](https://github.com/user-attachments/assets/31e32d00-c078-4076-ba25-0b0b76c1dbee)

![image](https://github.com/user-attachments/assets/e6f8f849-48f4-4930-a412-b813a3684166)

![image](https://github.com/user-attachments/assets/aba2a328-f719-44da-a0ad-f162a10b1d88)

![image](https://github.com/user-attachments/assets/8cba24e3-4b8a-4d9b-9225-0faccbb5293f)

TestBed" is a central utility used to configure and initialize a testing environment for your components and services, essentially creating a simulated Angular module to test against, while "fixture" is a wrapper around a specific component instance within the TestBed, providing access to interact with its template and DOM elements during a test.

ComponentFixture provides methods like detectChanges() which runs change detection on the component, debugElement and nativeElement which are used to access the component's template, and whenStable() which is used to wait for asynchronous activities to complete before running tests.

![image](https://github.com/user-attachments/assets/f6dbf053-e0ed-4bf5-9b3d-ddad48dd6a5c)

![image](https://github.com/user-attachments/assets/91f488a9-1e4f-4f7e-afd7-eef8d8bfa89a)

- TestBed.override: The TestBed.override method allows you to override the configuration of a module or component for the purpose of testing. This is often used to change the providers of a component, or to add a spy on a service.

- TestBed.get: TestBed.get method is used to get the instance of a service or component that has been created by the TestBed. This allows you to access the methods and properties of the service or component for the purpose of testing.

- TestBed.inject: TestBed.inject method is used to get the instance of a service or component that has been created by the TestBed. This allows you to access the methods and properties of the service or component for the purpose of testing.

- TestBed.compileComponents() : TestBed.compileComponents() method is used to compile the components after the configureTestingModule is called.

- DebugElement: DebugElement is a testing-specific wrapper around a DOM element. It allows you to interact with the element's properties and trigger events in the same way that you would interact with a real element in the browser.

- Fixture.whenStable(): whenStable method is used to wait for all the asynchronous activities to complete before running the test.

- Fixture.detectChanges(): detectChanges method is used to run change detection on the component and update the view with the latest data.

- Fixture.debugElement.query(By.css()): debugElement.query method is used to query for elements in the component's template.

- Fixture.debugElement.injector: debugElement.injector is used to get the Injector associated with a specific debug element. It can be used to retrieve instances of services that are provided to the component.

![image](https://github.com/user-attachments/assets/432a61fb-105f-4ce9-84f2-5e50e1c69c83)

- spyOn: The spyOn function is used to create a spy on a function that is called within the code being tested. This is useful for testing that a function is called with the correct arguments, or for testing that a function is called a certain number of times.

- Mocks: Mocks are objects that mimic the behavior of real objects in order to test the code that depends on them. In Angular, mocks are often used to replace services that are called by the component or directive being tested.

![image](https://github.com/user-attachments/assets/64653143-bb18-427e-b602-3fc87450cfa6)

![image](https://github.com/user-attachments/assets/7681a32c-df57-444b-850c-907faebe907d)

![image](https://github.com/user-attachments/assets/e974d120-367c-4e37-a993-351024ee2506)

![image](https://github.com/user-attachments/assets/5f070e7d-afa6-41a9-976c-a46bbabaf675)

![image](https://github.com/user-attachments/assets/258cc271-aa5d-4a3e-a076-891569a49bd5)

-  Unit test on ngClass and ngStyle Binding
-  Unit test on Attribute Binding 
-  Unit test on event Binding

- WhenStable, Async Test and twoWay data binding unit test

![image](https://github.com/user-attachments/assets/18397a29-68b1-4646-bd88-0b2ade0fd1bf)

![image](https://github.com/user-attachments/assets/79f83ec9-ce20-42da-a795-1b3b106c3874)

![image](https://github.com/user-attachments/assets/5220659f-ef95-4e0e-b9fd-495f00109370)

- Unit Testing on Conditional Rendering (If condition) 
- Angular Unit test on ngSwitch
- Angular unit test on ngFor 

![image](https://github.com/user-attachments/assets/52cad85b-cd9d-4bc7-8f9f-cdfa98e851e9)
![image](https://github.com/user-attachments/assets/9379f6a7-1bdb-428d-aa50-4254c23c90bd)

![image](https://github.com/user-attachments/assets/f5825510-3881-4a71-a2a0-185e9d00528f)

- Angular Unit test case on input output directive 
![image](https://github.com/user-attachments/assets/2cd57407-4e63-4f7f-a1dc-cfb58c170b21)

![image](https://github.com/user-attachments/assets/89e6d6b9-d40d-40b8-a457-460caa28aff2)

![image](https://github.com/user-attachments/assets/5566f1eb-2d79-4a07-aaa5-79138dec6414)

![image](https://github.com/user-attachments/assets/9907e7ed-1743-4323-ab61-46a1cf9f4b2d)

![image](https://github.com/user-attachments/assets/cdfe5d73-e904-43eb-ab32-e903828de71b)

![image](https://github.com/user-attachments/assets/b349a8cb-3e07-46b4-be3e-17b47c6e2612)

![image](https://github.com/user-attachments/assets/96e428a3-65ba-4b6e-b9db-d9dbdd927984)

- Angular Unit test case for Subscribe method 
- CreateSpy , createSpyObj and spyOn in angular unit test

![image](https://github.com/user-attachments/assets/a700c72a-55d6-4bcd-aa9c-98ba4d879d2b)
![image](https://github.com/user-attachments/assets/f6a62c1b-6521-4ffc-ba28-285ef833440e)

![image](https://github.com/user-attachments/assets/46d71e12-de71-4a87-8f7e-e9c600edfcb9)

