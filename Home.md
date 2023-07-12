# Class
## PostData
서버에 데이터를 전송하기 위한 클래스입니다. 정수, 실수, 문자열, 1차원 배열을 지원합니다.

```C#
PostData postData = new PostData();
postData.AddInt(5);
```

PostData 클래스 오브젝트를 생성 후 데이터를 넣습니다. 넣은 순서 그대로 저장됩니다.

```C#
PostData postData = new PostData()
    .AddInt(1)
    .AddInt(2)
    .AddInt(3);
```

메소드 체이닝을 지원합니다. 데이터 추가 메소드의 반환값은 this입니다.

```C#
PostData postData = new PostData()
    .AddIntArray(new int[] { 1, 2, 3 })
    .AddFloatArray(new float[] { 1.0f, 2.0f, 3.0f });
```

지원하는 자료형은 정수, 실수, 문자열, 정수 배열, 실수 배열, 문자열 배열입니다.

## GetData
서버로부터 데이터를 받기 위한 클래스입니다. 정수, 실수, 문자열, 1차원 배열을 지원합니다.

```C#
GetData getData = ServerAPI.GetServerData("key");
```

GetData는 new로 생성하지 않고 서버로부터 데이터를 받는 메소드를 이용하여 오브젝트를 얻습니다.

```C#
int a = getData.GetInt();
float b = getData.GetFloat();
```

GetData 오브젝트에 대해서 Get 메소드로 데이터를 받아올 수 있습니다. 별도의 예외처리가 없기에 넣은 순서 그대로 데이터를 꺼내야 합니다.

```C#
int[] a = getData.GetIntArray();
```

정수, 실수, 문자열에 대한 데이터를 꺼낼 수 있습니다.

# ServerAPI
서버와 통신을 위한 API 클래스입니다. 정적 메소드를 이용합니다.

```C#
ServerAPI.Start("GroupName");
```

API를 그룹 이름과 함께 시작합니다. 클라이언트로부터 데이터를 받을 때에 동일한 그룹 이름을 가진 클라이언트만 그 데이터를 받습니다.
API를 사용하기 전 필수적으로 호출되어야 합니다.

```C#
ServerAPI.PostServerData("Key", postData);
```

주어진 키 값에 해당하는 데이터를 서버에 저장합니다. 동일한 키를 이용하여 저장한 데이터를 가져올 수 있습니다.

```C#
GetData getData = ServerAPI.GetServerData("Key");
```

키 값으로 서버에 저장된 데이터를 가져옵니다. 그 키에 대한 데이터가 없다면 null이 반환됩니다.

```C#
ServerAPI.PostClientData("GroupName", postData);
```

현재 접속된 클라이언트들 중에서 동일한 그룹 이름을 가진 모든 클라이언트에게 데이터를 보냅니다.

```C#
GetData getData;
if (ServerAPI.GetClientData(out getData))
{
    int x = getData.GetInt();
}
```

클라이언트로부터 받은 데이터가 있는지 확인하고 있다면 그 데이터를 하나 가져옵니다.

# Example
## ServerData

```C#
ServerAPI.Start("GroupName");
GetData getData = ServerAPI.GetServerData("MyKey");
if (getData == null)
{
    ServerAPI.PostServerData("MyKey", new PostData().AddInt(0));
}
else
{
    int value = getData.GetInt();
    ServerAPI.PostServerData("MyKey", new PostData().AddInt(value + 1));
}
```

MyKey의 값을 1 증가시키는 예제로 값이 없다면 0으로 시작합니다.

## ClientData

```C#
ServerAPI.Start("GroupName");
GetData getData;
while (ServerAPI.GetClientData(out getData))
{
    int x = getData.GetInt();
    float y = getData.GetFloat();
}
```

읽을 수 있는 모든 데이터를 한 번에 읽는 예제입니다. Update 함수에서의 동기화에서 사용할 수 있습니다.

```C#
ServerAPI.Start("GroupName");
GetData getData;
while (ServerAPI.GetClientData(out getData))
{
    int code = getData.GetInt();
    if (code == 1)
    {
        float f = getData.GetFloat();
    }
    else
    {
        string s = getData.GetString();
    }
}
```

여러 종류의 데이터를 수신할 수 있을 때에 이를 나누는 예제입니다. 데이터의 처음에 데이터를 구분하는 코드를 넣고 이 코드에 따라서 분리합니다.