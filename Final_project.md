# Play Story
## Feature
* Log in ผ่าน Facebook
* เลือกวันที่จะบันทึก
* เลือกตัวละครแทนตนเองได้ในแต่ละวัน
* บันทึกแต่ละช่วงเวลาของวันได้ว่าไปทำอะไรมาอย่างไร
* เลือก icon ต่างๆเพื่อแทนสถานการณ์นั้น
* ระบุโลเคชั่น
* ดู Diary ที่บันทึกไปแล้ว และกดที่ Icon เพื่อดูข้อมูลที่บันทีกและ ตัวละครของเราจะเดินไปที่ Icon นั้น

## Wireframe
![wireframe](https://github.com/pattasing/final_project_android/blob/master/flowplaystory.PNG)

## UI ของแต่ละหน้า

<p align="center">
    <img src="https://github.com/pattasing/final_project_android/blob/master/24726042_1182030211930260_1230281830_o.png" alt="1" height="500" width="250"><br>หน้าแรกของ Applicstion เป็นหน้าที่ใช้ในการ log in<br>
    <img src="https://github.com/pattasing/final_project_android/blob/master/24818946_1182030198596928_1703730658_o.png" alt="2" height="500" width="250"><br>หน้าแสดง profile ของ user วันที่ปัจจุบันและรายการ Diary ที่บันทึกไว้<br>
    <img src="https://github.com/pattasing/final_project_android/blob/master/24740143_1182030055263609_1835472547_o.png" alt="3" height="500" width="250">
<img src="https://github.com/pattasing/final_project_android/blob/master/24726321_1182030181930263_884719103_o.png" alt="3" height="500" width="250">
<img src="https://github.com/pattasing/final_project_android/blob/master/24726297_1182030158596932_1833497867_o.png" alt="3" height="500" width="250"><br>หน้าในการเพิ่มวันที่ต้องการบันทึก เลือกวันที่ผ่าน Date Picker และเลือก Icon<br>
    <img src="https://github.com/pattasing/final_project_android/blob/master/24819142_1182030128596935_1387181363_o.png" alt="4" height="500" width="250">
<img src="https://github.com/pattasing/final_project_android/blob/master/24726027_1182030068596941_1203409150_o.png" alt="4" height="500" width="250">
<img src="https://github.com/pattasing/final_project_android/blob/master/24725987_1182030098596938_481264974_o.png" alt="4" height="500" width="250"><br>
<img src="https://github.com/pattasing/final_project_android/blob/master/24740303_1182030108596937_1888269484_o.png" alt="4" height="500" width="250"><br><br>หน้าในการเพิ่มช่วงเวลา ข้อความและสถานที่ต่างๆที่จะบันทึกในวันนั้นๆ<br>
    <img src="https://github.com/pattasing/final_project_android/blob/master/24651122_1182030048596943_1968793553_o.png" alt="5" height="500" width="250"><br>หน้าแสดงรายการบันทึกภายในวันนั้นๆ โดยกดที่ icon เพื่อแสดงรายละเอียดที่บันทึกไว้และให้ตัวละครเดินไปที่ icon นั้น<br>
</p>

## APIs
### Log in Facebook


    loginButton.registerCallback(callbackManager, new FacebookCallback<LoginResult>() {
            
            @Override
            public void onSuccess(LoginResult loginResult) {
                handleFacebookAccessToken(loginResult.getAccessToken());
            }

            @Override
            public void onCancel() {
                Toast.makeText(getApplicationContext(), "Cancel", Toast.LENGTH_SHORT).show();
            }

            @Override
            public void onError(FacebookException error) {
                Toast.makeText(getApplicationContext(), "Error", Toast.LENGTH_SHORT).show();
            }
        });

* https://developers.facebook.com/docs/facebook-login/android

### Google Places API


        public void buttonPickMap(View view) {
        PlacePicker.IntentBuilder builder = new PlacePicker.IntentBuilder();
        try {
            Intent intent = builder.build(AddItemDate.this);
            startActivityForResult(intent, PLACE_PICKER_REQUEST);
        } catch (GooglePlayServicesRepairableException e) {
            e.printStackTrace();
        } catch (GooglePlayServicesNotAvailableException e) {
            e.printStackTrace();
        }}
        @Override
        protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == PLACE_PICKER_REQUEST){
            if (resultCode == RESULT_OK){
                Place place = PlacePicker.getPlace(AddItemDate.this, data);
                textPickLocation.setText(place.getName());
                itemTime.setLocation(String.valueOf(place.getName()));
            }
        }}

* https://developers.google.com/places/android-api/placepicker

## Link VDO Present&Review
* [Link VDO](https://www.youtube.com/watch?v=k0zU9v5ngEI&t=1s)

## Link APK
* [Link APK](https://drive.google.com/file/d/130vfLf_sMWTHLMJM6G6wvwGZoKcES3wk/view?usp=sharing)

## Test
### FullCoverageTest
<img src="https://github.com/pattasing/final_project_android/blob/master/fullCoverageTest.png" alt="5" height="240" width="1142">

### TestSuite 
* เนื่องจากการกรอกวันที่ เวลา และการเลือก Icon เป็นการกดเลือกจาก picker จึงทดสอบแค่กรอกกับไม่กรอก

<img src="https://github.com/pattasing/final_project_android/blob/master/ValidateTest.png" alt="5" height="530" width="919">

## Play Store
* [Play Store](https://play.google.com/store/apps/details?id=kmitl.playstory.pattasing.playstory)

## Monkey
* adb shell monkey -p kmitl.playstory.pattasing.playstory -s 01418546 10000
* [Monkey Test](https://www.youtube.com/watch?v=OcnjoHn_bMQ&feature=youtu.be)