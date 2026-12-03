# Wassup-Noonssup

2019년 팀 프로젝트(집중교육 9조)의 기록입니다. 사진 한 장과 성별을 받아 닮은 연예인을 모델 세 개로 한 명씩 고르고, 고른 연예인의 눈썹을 사용자 얼굴에 합성해 보여 주던 웹 서비스입니다.

## 논문

같은 내용을 논문 「얼굴인식 CNN 모델을 활용한 눈썹 모양 추천 서비스」로 정리해 2019 한국소프트웨어종합학술대회에서 발표했습니다(한국정보과학회 논문집 2019.12, 1472–1474쪽, [DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE09301970)).

## 구조

Express(Node.js) 서버가 사진을 받고, Python 스크립트가 얼굴을 처리합니다.

| 단계 | 파일 | 내용 |
| --- | --- | --- |
| 업로드 | `views/index.ejs` | 사진 한 장과 성별을 받습니다. |
| 처리 흐름 | `routes/make_face.js` | 받은 사진으로 아래 Python 스크립트를 차례로 실행하고 결과 페이지를 돌려줍니다. |
| 얼굴 정렬 | `facealign.py` | dlib으로 얼굴과 68점 랜드마크를 찾아 얼굴을 정렬합니다. |
| 닮은 연예인 분류 | `return_class.py` | 정렬한 얼굴을 성별별 Keras CNN 모델 세 개로 각각 분류합니다. |
| 눈썹 합성 | `assemble_eyebrow.py` | 고른 연예인의 눈썹 영역을 랜드마크로 나눈 들로네 삼각형 단위로 변형해 사용자 얼굴에 합성합니다. |
| 결과 | `template.js` | 원본, 합성 결과 세 장, 고른 연예인 세 명을 나란히 보여 줍니다. |

## 가져온 코드

- `align_dlib.py`는 [OpenFace](https://github.com/cmusatyalab/openface)의 파일입니다. [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) 라이선스이며 파일 상단의 저작권 표기를 그대로 두었습니다.
- `facealign.py`는 Adam Geitgey의 [얼굴 정렬 예제](https://gist.github.com/ageitgey/82d0ea0fdb56dc93cb9b716e7ceb364b)를 바탕으로 고쳐 썼습니다.
- `assemble_eyebrow.py`는 『파이썬으로 만드는 OpenCV 프로젝트』(이세우, 인사이트)의 [얼굴 합성 예제](https://github.com/dltpdn/insightbook.opencv_project_python/blob/master/10.apdx/face_swap.py)를 눈썹 영역에 맞게 고쳐 썼습니다.

## 실행

2026년 12월에 저장소를 정리하면서 실행에 쓰던 이미지·모델 파일과, 함께 올라가 있던 의존성 폴더·외부 라이브러리 사본·캐시·로그 파일을 뺐습니다. 따라서 그대로는 실행되지 않습니다.

- 분류 모델 가중치(`models/*.h5`)는 포함하지 않습니다.
- 얼굴 랜드마크 모델은 [dlib-models](https://github.com/davisking/dlib-models)에서 `shape_predictor_68_face_landmarks.dat.bz2`를 받아 압축을 푼 뒤 저장소 루트에 두면 됩니다. 이 모델은 학습 데이터의 라이선스 때문에 상업적 사용이 제한됩니다.
- 의존성은 2019년 버전 그대로이며 관리하지 않습니다.
