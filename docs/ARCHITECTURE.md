# opencv 소프트웨어 설계

Open Source Computer Vision Library


### 실행과 구성

`apps/interactive-calibration/main.cpp`, `modules/calib/src/main.cpp`, `modules/features/src/main.cpp`, `modules/geometry/src/main.cpp`, `modules/imgproc/src/main.cpp`, `modules/objdetect/src/main.cpp`, `modules/stereo/src/main.cpp`, `CMakeLists.txt`

### 소스 배치

추적 파일이 있는 주요 경로는 `modules/`, `doc/`, `hal/`, `platforms/`, `cmake/`, `apps/`, `docs_sphinx/`입니다.

### 변경 검증

관련 검사는 `apps/pattern-tools/test_charuco_board.py`, `apps/python_app_test.py`, `cmake/checks/ffmpeg_test.cpp`, `cmake/checks/vtk_test.cpp`, `doc/tutorials/dnn/dnn_text_spotting/text_rec_test.png`, `doc/tutorials/features/feature_flann_matcher/images/Feature_FlannMatcher_Lowe_ratio_test.png`, `doc/tutorials/features/feature_flann_matcher/images/Feature_FlannMatcher_Result_ratio_test.jpg`에서 확인할 수 있습니다.

### 관련 프로젝트 문서

`CONTRIBUTING.md`

### 적용 문서

- `CONTRIBUTING.md` (3행)

### 빌드와 입력 데이터

- `CMakeLists.txt`가 포함하는 하위 빌드 정의에는 `hal/carotene/hal/CMakeLists.txt`, `hal/fastcv/CMakeLists.txt`, `hal/armpl/CMakeLists.txt`, `hal/kleidicv/CMakeLists.txt`, `hal/ndsrvp/CMakeLists.txt`, `hal/riscv-rvv/CMakeLists.txt`이 있습니다.
- 주요 추적 파일은 `CMakeLists.txt`, `apps/CMakeLists.txt`, `doc/CMakeLists.txt`, `docs_sphinx/CMakeLists.txt`, `include/CMakeLists.txt`, `modules/CMakeLists.txt`, `samples/CMakeLists.txt`, `3rdparty/clapack/CMakeLists.txt`, `doc/DoxygenLayout.xml`, `doc/footer.html`, `doc/header.html`, `apps/interactive-calibration/calibController.cpp`, `apps/interactive-calibration/calibPipeline.cpp`, `apps/interactive-calibration/defaultConfig.xml`, `apps/interactive-calibration/frameProcessor.cpp`, `apps/interactive-calibration/main.cpp`입니다.

### 테스트로 고정한 동작

- test_aruco_dicts (`apps/pattern-tools/test_charuco_board.py`)
- test_aruco_marker_sizes (`apps/pattern-tools/test_charuco_board.py`)

검토 기준 커밋은 `1c95ae500d9dbb771dab229c6119464ad6037e8e`입니다.
