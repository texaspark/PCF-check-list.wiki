1.	분류	           유형	                  주요 내용	                           수행 단계	              비고


2."MES Replatform 검증"	 "기능검증"  "MES 시스템이 PCF PaaS상에서 정상동작여부확인"	"※ 대상 업무 협의 후 결정" 
                                                                                         - 업무 프로세스 1~2개 선정
	
3.		        "성능검증"  "MES 시스템 PCF PaaS상에서 성능측정"	    "1)성능테스트 도구설치및구성(jmeter, ngrinder등)"
                                                                               - 부하 발생기 개수
                                                                             "2)성능 테스트 목표 설정"
                                                                               - 기존 시스템과 비교 또는 목표 TPS 설정
                                                                              "3)테스트 수행"	

4."애플리케이션 개발 지원"    "개발공간 생성"   "개발자가 애플리케이션을 배포할수있는 개발공간을 할당"  "1)App Manager에서 조직과 
                                                                                                   공간을 생성"
                                                                                                "2.App Manager에서 개발자 
                                                                                                 e-mail로 초청 이메일 전송
                                                                                                (SMTP 구성 불가시, 관리자가 
                                                                                                 command line 으로 처리)
	
5.		"Marketpalce를통한 Backend Service생성"	"개발에 필요한 Database, IMDG, 
                                                         Message Queue를 Marketplace에서 
                                                         선택하여 생성 및 사용"	             "1)App Manager에 접속하여 
                                                                                              Market Place 메뉴를 선택"
                                                                                             "2)MySQL, Redis, Rabbit MQ 중 
                                                                                                 필요 서비스 선택
                                                                                             "3)서비스 생성 및 
                                                                                                 Application에 Binding"
                                                                                            "4)(Optional)Spring Boot로 개발
                                                                                            된 App은 Auto configuraiton을 
                                                                                            사용하여 Code 수정없이 Restaging 
                                                                                             및 Restart로 반영"
	
6.		"개발자 배포"	"개발자 IDE 환경을 통해 개발환경에 애플리케이션 배포"	  "1)IDE(Eclipse, STS, IntellJ, 
                                                                                          Visual Studio)에 cf plug-in 설치"
                                                                                          "2)Git Repository에서 개발 
                                                                                           Project pull(개별 branch 생성)"
                                                                                          "3)Build후 PCF에 IDE에서 직접배포"
                                                                                           "4)배포 후 애플리케이션 테스트"
	
7.		"스테이징 배포"	"개발 완료 후 스테이징 환경으로 애플리케이션 배포"	            "1)개별 git branch에서 code를 
                                                                                                staging branch에 merge"
                                                                                             "2)git webhook을 통한 jenkins 
                                                                                             pipeline 호출"
                                                                                            "3)jenkins pipeline에서 build 
                                                                                          작업수행 및 PCF Staging공간에배포"
                                                                                            "4)jenkins pipeline에서 자동화 
                                                                                              테스트 수행"	

8.		"운영환경 배포"	 "스테이징 배포/테스트 완료 후 수동또는자동으로 수행"	"방안1) 스테이징 배포 및 자동화 테스
                                                                                              트 완료 후 바로 운영환경 배포"
                                                                                         "방안2) 스테이징 테스트 결과를 운영
                                                                                            자에게 통보 후 운영자가 Jenkins 
                                                                                             pipeline 실행"
	
9."어플리케이션 운영"	"무중단 배포	 "운영중인 사이트를 중단하지않고 변경된 프로그램배포"    "방안1) 운영자가 수동 무중단 배
                                                                                              포(Blue/Green)"
                                                                                            - cf 명령어를 사용하여 무중단배포
                                                                                             "방안2) Jenkins pipeline을 구
                                                                                              성하여 무중단 배포 수행 자동화"
	
10.		       "롤링 업그레이드"	  "운영중인 사이트를 중단하지않고 JDK,WAS 버전 업그레이드"    "1)현재 운영중인 앱의 
                                                                                                  Tomcat version을 7.x ->                                                                                               
                                                                                                  8.x로 upgrade"
                                                                                                   (cf manifest에서 수정)
                                                                                                  "2)무중단 배포 기법을 사용
                                                                                                   하여 신규 버전 배포 후 
                                                                                                   이전 버전 인스턴스 중단
                                                                                                - 운영자 수동 조작 및 
                                                                                               Jenkins pipeline으로 자동화"
	
11.		"A/B 테스팅"	"운영중인 사이트의 일부분을 다른버전으로 구성하여 사용자반응정보수집"	  "1)화면 일부분의 배경색 또
                                                                                               는 디자인을 변경한 B버전 배포
                                                                                                     ( 운영 중 버전은 A ) 
                                                                                                 "2)기존 애플리케이션 라이팅 
                                                                                                    경로에 B버전 추가"
                                                                                                  "3)A버전과 B버전으로 균등
                                                                                             (round-robin)하게 서비스 제공"
	
12.		"애플리케이션성능 모니터링"	"운영 중인 애플리케이션 성능을 모니터링" 	  "1)애플리케이션의 응답시간 확인"
                                                                                          "2)애플리케이션 컨테이너 CPU, 
                                                                                            Memory, Disk 사용량 확인"
                                                                                           "3)애플리케이션 관련 로그 확인"
	
13.		"애플리케이션 Call Trace"	"애플리케이션간 호출 관계 추적"	       "※ Spring Framework사용 App에 한정"
                                                                                           "1)대상 애플리케이션에 Zipkin 
                                                                                              annotation 추가"
                                                                                         "2)업무절차에 따라 애플리케이션사용"
                                                                                          "3)PCF Metric 화면에서 
                                                                                            Call Trace 확인"	

14.		"온디멘드 Backend Service 생성"	"운영 필요에 따라 Backend 서비스 생성하여 
                                                 자원을 효율적으로 관리"	                   "1)Marketplace에서 on-demand 
                                                                                    service(Redis,RabbitMQ,Postgresql)선택"
                                                                                       "2)서비스 인스턴스 생성 작업 진행 - 
                                                                                         VM 생성 및 Package 구성"
                                                                                         "3)서비스 생성 완료 후 애플리케이션 
                                                                                          Binding 및 사용"	

15."확장성"	"Auto-Scaling"	 "사용량을 단계적으로 증가시키면서 
                                  운영서버가 단계적으로 확장, 축소                       "Case-1)애플리케이션 컨테이너 CPU 
                                                                                        Utilization이 80% 이상 시, 인스턴스
                                                                                        를 최대 5개까지 증가"
                                                                                      "Case-2)애플리케이션 컨테이너 CPU 
                                                                                        Utilization이 10% 이하 일때 1개까지 
                                                                                        단계적으로 축소"
                                                                                       "Case-3)응답시간, Throughput 기반으로 
                                                                                          Auto-scaling 룰 지정 및 테스트"	

16."가용성테스트"	 "App 인스턴스 복구"	"애플리케이션 중단시 복구시간 측정"
                                                 Application Instance가 crash된 경우, 
                                                즉시 새로운 Instance를 시작하여 장애복구가 
                                                이루어 지는가?"	                           "1)애플케이션 컨테이너에 접속"
                                                                                            "2)java process kill"
                                                                                            "3)cf app <app-name>으로 바로 
                                                                                              재시작하는지 확인"	

17.		 "PaaS 프로세스 장애 복구"	"* Process 모니터링 및 복구"
                                                 Pivotal Cloud Foundry 구성 요소 VM내의 
                                                 주요 Process가 Crash된 경우, 
                                              10~20초 시간내에 해당 Process 장애를 감지 하고, 
                                              10~20초 내로 복구가 이루어 지는가?"	              "1)Router VM에 접속"
                                                                                              "2)Router Process를 강제 종료 
                                                                                              ( kill -9 <pid> )"
                                                                                                "3)10~20초 내에 다시 Router 
                                                                                                process가 재실행하는지 확인"	

18.		 "PaaS VM 장애 복구"	"Pivotal Cloud Foundry 구성 요소 VM 중 
                                         한 개의 VM을 Shutdown 했을 때, 
                                        1분 ~ 2분 내로 장애를 감지하고 수분내로 
                                        해당 VM이 복구 되는가?	                                "1)Router VM에 접속"
                                                                                                "2)Router VM 강제 Shutdown"
                                                                                                 "3)1~2분 내에 장애 감지"
                                                                                                4)Router VM 재생성 및 시작"	

19.		"IaaS 호스트 장애 복구"	"Pivotal Cloud Foundry를 탑재하고
                                       있는 IaaS Host Shutdown 시 정상 동작 확인	             "※ IaaS(vmware)의 Cluster HA 
                                                                                              동작시 PCF 정상 동작 확인"	

20.		"사용자 Session 유지"	"Redis를 Session 저장소로 구성하여 
                                         Session 유지 확인"	                             " ※ 샘플 페이지를 통한 Redis 
                                                                                              Session 저장소 사용 테스트"
                                                                                            " 1)애플리케이션 인스턴스를 3개로 
                                                                                             증가시킨다."
                                                                                             "2)샘플 페이지는 애플리케이션 인
                                                                                              스턴스 번호 또는 실행 환경을 식
                                                                                              별할 수 있는 정보 출력"
                                                                                              "3)임의의 애플리케이션 인스턴스
                                                                                               를 강제 중단"	

21.		"앱 실행 VM 장애시 서비스 지속"	"PCF Deigo Cell(앱 실행 VM)에 장애 발생시 
                                                애플리케이션서비스는 지속되는지 확인"	 "1)애플케이션 인스턴스를 2개로 증가"
                                                                                         "2)애플리케이션 인스턴스가 구동 중인 
                                                                                            Diego Cell VM 확인"
                                                                                          "3)Diego Cell VM 강제 종료"
                                                                                         "4)애플리케이션 정상 동작 여부 확인"	

22."모니터링 및 운영지원"	    "로그관리기능 검증"	          "통합로그관리"	                     "통합로그 수집 및 관리기능 확인"
	
23.		          "PaaS 시스템 현황 모니터링"	  "PCF를 구성하는 VM의 시스템 모니터링 대시보드"	
	
24.		  "PaaS 시스템 확장"	     "PaaS 시스템 증설이 필요한 경우 VM 
                                         생성 부터 시스템 구성까지 자동화 구성 지원"	            "앱 실행 VM 추가"
                                                                                                   "1)Ops manager 접속"
                                                                                                   "2)Elastic Runtime의 
                                                                                                     Resource config에서 
                                                                                               Diego Cell VM 개수 1개 증가"
                                                                                                    "3) 적용"	

====================아래 내용은 "24.PaaS 시스템 확장" 내용의 비고 내용=========================
"PaaS 시스템 확장을 위해 운영자가 수동으로 VM을 만들고 Agent 설치가 필요 없음."
"IaaS(vmware) 자원 부족시에는 신규 장비 입고 또는 유휴장비를 Vmware cluster에 추가하여 용량 증설"

