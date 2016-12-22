# Hyperledger

###선행

>1. Go 실습 -> [click](http://golang.site/go/article/1-Go-프로그래밍-언어-소개)  
**'Gopath'가 무엇인지는 무조건 알고 넘어가기**


>  2. Docker 실습 -> [click](http://www.slideshare.net/pyrasis/docker-fordummies-44424016)  
**program : process** vs **image : container** 



## 1. 'Docker'에서 'Hyperledger' 실행 

>실습 원문 사이트 -> [click](http://hyperledger-fabric.readthedocs.io/en/v0.6/Setup/Chaincode-setup/#writing-building-and-running-chaincode-in-a-development-environment)


#### (1) 도커 이미지 'hyper ledger image'  를 설치

	docker pull hyperledger/fabric-peer:latest
	docker pull hyperledger/fabric-membersrvc:latest
		  
#### (2) 편한 위치에 'blockchain' 폴더를 생성

#### (3) 폴더 안에 'docker-compose.yml' 파일 생성 후 아래 내용을 저장  

	membersrvc:
	  image: hyperledger/fabric-membersrvc
	  ports:
		- "7054:7054"
	  command: membersrvc
	vp0:
	  image: hyperledger/fabric-peer
	  ports:
		- "7050:7050"
		- "7051:7051"
		- "7053:7053"
	  environment:
		- CORE_PEER_ADDRESSAUTODETECT=true
		- CORE_VM_ENDPOINT=unix:///var/run/docker.sock
		- CORE_LOGGING_LEVEL=INFO
		- CORE_PEER_ID=vp0
		- CORE_PEER_PKI_ECA_PADDR=membersrvc:7054
		- CORE_PEER_PKI_TCA_PADDR=membersrvc:7054
		- CORE_PEER_PKI_TLSCA_PADDR=membersrvc:7054
		- CORE_SECURITY_ENABLED=true
		- CORE_SECURITY_ENROLLID=test_vp0
		- CORE_SECURITY_ENROLLSECRET=MwYpmSRjupbT
	  links:
		- membersrvc
	  command: sh -c "sleep 5; peer node start --peer-chaincodedev"


#### (4) 터미널에서 'docker-compose up' 입력 후 아래처럼 실행되면 성공  

![](https://lh3.googleusercontent.com/_YH33Z3DI9rtsVEe8DrapiskHc_MQSXDD9VQ1x74_SO9YcDIZBuV_SYCX5Cj7EP8KMuOhUl2h5bfrAolv0N_V08tDnJOoNVWjiZY6GjV8vUICrTGcQm040lMiSsHXtggReA9HPOI_YJchFjC4o-YnCOvXBwuXUzPb7sefVRpY5IHNtf3rjzSkOj3Eu1-SRTmmjwnZlXyX_tWfZyPjBykO4aezGhHl9C3zsU8uLfxOSXmnh2Yz8t1ZaR3Q__JlCeCCd6qv3P_YEXTmdY3pZCdCduMB3nyPZI0WkOZhrrn13Mnp51MCFtdBWRU_uhx9zX2c7HcC4ZMTV80_YBtOkppvR1aGyHX0BUcRhJJHrXuPNVW47mKB7DLPSYSL9QlirVo0nFzPELYTDhAZEaRDsNaHmpvuez0E08dLFDPq3aVli1cwwUKMBdJayk-nHv5ctPSTY6LTK_9xqECeiZOk6Kpqec8A9tBB15Ptim_8c574j26vdPyfgAhBcb7aEJl1ufUR7x0sUZwTS1fl5MgpbtIPHuOUylmcJLKRdC0_TGTN82PiDKM1WRXnh_yrNR-7T5loPoHLpMBLDOP0r8RFy_VfFqjEuQ8aP_baHpB9qjSdVfHKFiZvg0=w2086-h1186-no)


## 2. 'ChainCode' 실행 (Go lang)
> - '$GOPATH' 관련 내용은 'Go 실습에 나옴.
> - Window에서는 'git'을 따로 설치해야할 수 있음.
> - Window에서는 명령어가 조금 다를 수 있음.
	 
#### (1) download the sample chaincode  
>'curl'에서 에러 생기면 [click](http://tyboss.tistory.com/entry/Windows-윈도우에서-curl-설치-및-사용법)  

The chaincode project must be placed somewhere under the **src** directory in your local **$GOPATH** as shown below.
	
	mkdir -p $GOPATH/src/github.com/chaincode_example02/
	cd $GOPATH/src/github.com/chaincode_example02
	curl --request GET https://raw.githubusercontent.com/hyperledger/fabric/master/examples/chaincode/go/chaincode_example02/chaincode_example02.go > chaincode_example02.go
  
#### (2) clone the Hyperledger fabric to your local $GOPATH
	mkdir -p $GOPATH/src/github.com/hyperledger
	cd $GOPATH/src/github.com/hyperledger
	git clone http://gerrit.hyperledger.org/r/fabric
	  

#### (3) build your chaincode.
	cd $GOPATH/src/github.com/chaincode_example02
	go build
	
#### (4) 터미널에서 아래 커맨드를 입력
	CORE_CHAINCODE_ID_NAME=mycc CORE_PEER_ADDRESS=0.0.0.0:7051 ./chaincode_example02
	
#### (5) 맨 아래 'Received REGISTERED'가 나오면 성공

![](https://lh3.googleusercontent.com/XkRJWjT0LSRzKQwPdUz2ueRyNJsz9aqpVRN-vcYGqEMZ7UG_2zlADlPSu0JaeEPbz2wKR2N7E6josehX8bwysCYPIT7h-NhzVjynJp6ZtXfInk_zUr_xvJyDjuc_M4L1dvJxHUtfkkbmhdOVoOA4c76SioyTblBxObozwFhkdTVsEco81u9emMnoELfvyjwRLtGU9gQyzjMOYG8oClIwl0CHVTtMmkfvElmeq_F4xZS1sVssz5ef3b4Ty7gsgEzJmj4i5OfOkrpDiXCi-lnVAB-cA-XWjg7IsU4Uc7Dhxucm-Q9cyIifbzOgajP5BhHVRZQ2S0Qy7_1yI249OGGIYog_gtdM5Mzv0ywQWSoZNVazFTS0LP56W75uaAj54rqERzF8_Nf9_SqdZNcW58BBIg6jmGDbij-cjtBHHuAfRedcR-87Mm5mSKiz1183v2DB3Z46YjLAn4L3kBUxOpn7i_Hok52m6UpMzApLcWadNk0GNCkFZUl6OlOhstw30gV5Vsk1e27gBVCtkqt6sAzOICuqmiWLcnXi5ft83LTcftDZqXIJRY-akvqYkK04whrsaYkrMXaOJmsTzuYDsM9T3ZISLQLa9Z6WIcFF0cAGlQIyFqAAATU=w1138-h372-no)


## 3. REST API를 이용해서 hyper ledger 시스템에 접근

#### (1) 'Chrome'에서 'Postman' 앱을 설치 -> [click](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop?utm_source=chrome-ntp-icon)
![](https://lh3.googleusercontent.com/q1fVE11hvW0BkCocEPnJp7aCrRMyCMfAvZigEXvuSu4DQeZhJPf6Pb2U9oFA2rPVMh6GhleNI6cgo9nCyT61onnjO1k8YDISQFPnjf5xdgqvfz5V-fYmu-ibpPBHVnQBFH8fTA0mjykPl22-KL4fE9cXhx52xMAjqKaGqiLxWMFhg7hyDIpL-CLtT3rLbAwswp8S916rnViGqZJ0PIgP1YQ42rsY7KxUCQEw85Jxv94bTPLMWoWGCwU7Gx48TGaTfVcjk8JGJ_vz8-hj1cbCJ6ZZCiCoQSdmBv6RJ38Gbasid-fO4RZWxkL0CeI8x45F5anXyhdSBYBR0KFw2oUE8oZy8SVprWoat57Se1wN6d1BOoh5ZmEh2HS6C1IsA2HMa4PwmNcdl0bJwyB0rAkC7fAc4wdkCQgvkFVa5CY-5l7HgfRV6WWbuAV1dfkh5zSgiA33pmwPH7Vlsm8VHjPLXU0c8S3vsSFSvsmBgLY1dz5d4c_ojhQxSbJUknYr87kDHbU3tNFyDaIKAI4dGLUE3YK6Ok3eDD5fz-nqQ0eTB1inibvoqlsUrbGIqCEunKWZZCUoh_nhaJ9LvlWWlWzDB8x1YTg_oPdS4deijI_j9NgMxcf-2lw=w2366-h1624-no)
#### (2) REST API 요청하기
  - 'GET'을 'POST'로 변경
  - url 추가

		http://127.0.0.1:7050/registrar
  - Body 클릭
  - raw format 클릭 및 입력

		{
		  "enrollId": "jim",
		  "enrollSecret": "6avZQLwcUe9b"
		}
- Return message 확인


		Login successful for user 'jim'.


#### (3) [여기](http://hyperledger-fabric.readthedocs.io/en/latest/Setup/Chaincode-setup/) 하단에 더 많은 요청 예제가 있으니 다 해보자.