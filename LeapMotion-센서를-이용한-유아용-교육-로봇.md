<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&color=auto&height=200&section=header&text=🖐LeapMotion%20센서를%20이용한%20유아용%20교육%20로봇&fontSize=40" /></p>

<p align="center"><img src ="https://github.com/KIMGUUNI/KIMGUUNI/assets/142488092/c81e53c1-2211-4882-9078-29ea1c0d51de" ></p>



> LeapMotion 센서로 손가락 개수를 인식하고 그 값에 따라 이동하는 로봇



<br>



## 1. 제작 기간 & 참여 인원

- 2019.01.01 ~ 2019.09.30
- 총 4인

## 2. 사용 기술

> H/W   
>
> Solidworks / 3D프린터   
> 지자기센서 / 라즈베리파이 / LeapMotion 센서

> S/W
>
> Java


## 3. 시스템 구성도

</br>

<p align="center"><img src ="https://github.com/KIMGUUNI/KIMGUUNI/assets/142488092/9a05ea4f-eccf-4570-987f-9e7429f13aec" ></p>


## 4. 주요 기능
노트북에 유아가 간단한 덧셈, 뺄셈 문제를 풀 수 있는 문제를 랜덤하게 출제가 됩니다.
유아는 문제에 대한 손가락 개수를 표현하고 노트북에 연결되어 있는 LeapMotion 센서가 개수를 파악하여 로봇에 데이터를 보내고 로봇이 숫자 말판 위에서 움직이게 됩니다.
여러 문제를 반복하고 화면에 점수를 출력하고 로봇은 원점으로 돌아오게 됩니다.

<details>
<summary><b>핵심 기능 설명 펼치기</b></summary>
<div markdown="1">

### 4.1 H/W(하드웨어)

<div align="center">

<img src = "https://github.com/KIMGUUNI/KIMGUUNI/assets/142488092/20a36420-2229-4121-8a1f-9f146c74fb73" >   

<img src = "https://github.com/KIMGUUNI/KIMGUUNI/assets/142488092/08afa634-1b9a-4a97-ba8b-b58ad5a5d046" >

</div>

<br>

- Solidworks로 차체의 외형과 나사, 기둥 등 부품 설계 
- 3D 프린터를 이용하여 제작 후 조립, 회로연결
- cpu로 라즈베리파이를 사용했으며 윈도우를 설치 한 후 노트북과 와이파이 통신


</br>

### 4.2 S/W(소프트웨어)

<div align="center">

<img src = "https://github.com/KIMGUUNI/KIMGUUNI/assets/142488092/13556fae-fb00-4868-be3c-45d414798b1d">

<img src = "https://github.com/KIMGUUNI/KIMGUUNI/assets/142488092/8adc00a2-d4dc-4c34-9caf-90d9ec2cf09d">


</div>

<br>

- 노트북에 간단한 덧셈 뺄셈 문제 여러번 출제 후 결과 출력
- LeapMotion 센서를 이용하여 손가락 개수를 인식하고 로봇으로 데이터를 전송
- 지자기센서를 이용하여 현재 상태를 저장하고 말판 이동이나 원점으로 이동 할 때 각도에 따른 양쪽 모터 제어


</div>
</details>

<br>

## 5. 핵심 트러블 슈팅
### 5.1 로봇 원점 이동

- 로봇이 이동한 상태에서 다음 문제를 풀 때 숫자 판 밖으로 나가는 문제가 생기게 되었습니다.
- 현재의 위치를 기억하고 있어야 모든 문제를 마치고 원점으로 돌아올 수 있었습니다.
- 이를 보완하고자 지자기센서를 사용해 현재 숫자판의 위치와 각도를 저장 한 후 다음 장소로 이동할 수 있게 되었습니다.

</br>

### 5.2 차체 외형

- 지자기센서가 환경에 따라 노이즈가 심하게 발생해서 회전이 원활하게 되지 않는 문제가 생겼습니다.
- 이를 해결하기 위해 서보모터를 사용해서 회전에 필요한 값만 모터에 입력시켜 회전시키고 오차를 센서로 수정하였습니다.
- 또 바퀴 두 개를 제거하고 그 자리에 구슬을 추가해서 오차 값을 줄였습니다.

</br>

## 6. 느낀점

> 하나의 기능을 구현하기 위해 H/W부터 S/W까지 정말 많은 과정이 필요하다는 것을 알았습니다.
> 그 과정에서 부품들을 어떻게 배치하며 공간의 효율을 높이고 불필요한 자원을 낭비하지 않게 설계하는 것도 중요하다고 느꼈습니다.
> 또 센서의 종류나 사용하는 환경에 따라 노이즈가 많이 발생했고 이런 문제를 해결하기 위해 다양한 지식이 필요하다는 것을 알았습니다.
