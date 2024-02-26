###支持版本

从1.0.5版本开始，本客户端支持和以文本方式调用PixelForce服务对指定的图片进行换脸。依赖的版本信息如下：

```xml
<dependency>
  <groupId>com.hiforce.pixel.open</groupId>
  <artifactId>pixel-force-open-client</artifactId>
  <version>1.0.5</version>
</dependency>
```

###样例代码
```java
public class TextSwapFaceSample01 extends BaseRemoteSample {

    public static void main(String[] args) {
        TextSwapFaceSample01 sample = new TextSwapFaceSample01();
        sample.run();
    }

    @Override
    public String getAccessKey() {
        return "YOUR_ACCESS_KEY";
    }

    @Override
    public String getAccessSecret() {
        return "YOUR_ACCESS_SECRET";
    }

    @Override
    public void execute() throws Exception {
        ResourceResult result = PixelForceClient.getInstance().getResourceList(ResourceClientRequest.builder().build());
        if (!result.getStatus().equals(ApiStatusEnum.SUCCESS.getCode()) ||
                CollectionUtils.isEmpty(result.getResources())) {
            throw new RuntimeException("Resources is empty");
        }
        String resourceId = result.getResources().get(0).getId();

        //Upload the Image which face to be replaced
        UploadResult uploadResult = uploadAttachment(resourceId, "/swap_face/01.png");

        TextSwapFaceClientRequest request = new TextSwapFaceClientRequest();
        request.setInputImagePath(uploadResult.getPath());
        request.getPrompt().setMainPositiveWords("French Beauty");
        request.getResult().setRedrawStrength(0.5f);
        request.getResult().setBatchSize(1);
        request.getResourceIds().add(resourceId);
        InvokeResult invokeResult = PixelForceClient.getInstance().textSwapFace(request);

        if (!invokeResult.getStatus().equals(ApiStatusEnum.SUCCESS.getCode())) {
            throw new RuntimeException("Invoke Failed");
        }
        System.out.println("Text Swap Face invoke Result:" + JSON.toJSONString(invokeResult));
        waitAndQueryTaskExecuteResult(invokeResult, resourceId);
    }

}
```

在样例代码中，我们需要：
* 填写您在原力到场中的ACCESS_KEY和ACCESS_SECRET
* 通过getResourceList()接口查询您当前的可用GPU资源
* 调用uploadAttachment()方法上传图片附件
* 设置参数，文本换脸的脸部绘制强度，建议取值范围在0.45 - 0.65 之间，强度过高会导致脸崩
