### Support Version

From version 1.0.5, this client supports calling PixelForce services in text format to swap faces in specified images. The dependency version information is as follows:

```xml
<dependency>
  <groupId>com.hiforce.pixel.open</groupId>
  <artifactId>pixel-force-open-client</artifactId>
  <version>1.0.5</version>
</dependency>
```

### Sample Code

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

In the sample code, we need to:

* Fill in your ACCESS_KEY and ACCESS_SECRET obtained from HiForce Dojo.
* Use the getResourceList() interface to query your current available GPU resources.
* Call the uploadAttachment() method to upload image attachments.
* Set parameters, such as the RedrawStrength for face swapping. It is recommended to set the value between 0.45 and 0.65. Setting the intensity too high may cause facial distortion.