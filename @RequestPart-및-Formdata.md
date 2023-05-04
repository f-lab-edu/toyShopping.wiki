```
@Target(PARAMETER)
@Retention(RUNTIME)
@Documented
public @interface RequestPart
```
- multipart/form-data 요청의 일부를 메서드 인자와 연결하는데 사용할 수 있는 어노테이션이다.
- application/json + multipart/form-data를 파라미터로 받아야 할 경우 @RequestPart를 사용한다.
- MultipartFile이 포함되는 경우에 MultiPartResolver가 동작하여 역직렬화를 한다.
- MultipartFile이 포함되지 않는 경우는 @RequestBody와 같이 HttpMessageConverter가 동작한다.
```
@RequestMapping(value = "/add", method = RequestMethod.POST)
public void saveItem(@RequestPart(name = "item") ItemDTO itemDTO, @RequestPart(name = "file") MultipartFile multipartFile) throws IOException {
    // 이미지파일저장
    UploadFile uploadFile = fileUploadService.uploadFile(multipartFile);
    itemDTO.setUploadFile(uploadFile);
    itemService.addItem(itemDTO);
}
```
- 클라이언트에 넘어온 item과 file을 나눠서 받고 있다. item의 datatype은 application/json이며 file의 datatype은 multipart/form-data이다.
- item과 file처럼 각각 datatype을 다르게 설정해서 controller에 넘기기 위해서는 FormData로 묶어서 넘겨줘야한다.
```
// FormData(); -> ajax fileupload
// let frm = $("#frm")[0];
let fileImg = $("#inputFile")[0].files[0];
let formData = new FormData();
let itemData = {
    "itemName" : $("#inputItemName").val(),
    "price" : $("#inputPrice").val(),
    "categoryId" : $("#3ndCateSel").val()
}

// 파일의 content-type은 multipart/form-data이기 때문에 JSON과 같이 쓸 수 없다. -> append로 추가
formData.append("item", new Blob([JSON.stringify(itemData)], {type: "application/json"}));
formData.append("file", fileImg);
```