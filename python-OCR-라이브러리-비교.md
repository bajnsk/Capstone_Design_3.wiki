### python OCR 라이브러리 비교

- ### [pytesseract](https://github.com/madmaze/pytesseract)
  - Google OCR API를 가져와서 python으로 쓸수있게 지원한 라이브러리
  - 가볍고 좋긴한데 결국 API를 가져와서 쓰는셈이라서 한소리 들을것같음;;
  - ㅅㅂ 테스트해보는데 에러 계속뜸
  - ㅎㅎ;;; 포기포기 한시간 삽질해봤는데 이거 못쓸듯 
- ### [EasyOCR](https://github.com/JaidedAI/EasyOCR)
  - 관리 잘되고 있는 라이브러리
  - 언어도 다양하게 지원함
  - 딥러닝 기반
  - [[데모 사이트](https://huggingface.co/spaces/tomofi/EasyOCR)]
  - 테스트 해봤는데 잘됨 굿!
  - 좀더 확인해봐야겠지만, 리턴해줄때 텍스트 위치도 같이줘서 번역텍스트 붙여서 이미지로 보여주는것도 가능성이 보임
- ### [keras-ocr](https://github.com/faustomorales/keras-ocr)
  - 기본적으로 텐서플로우 설치를 요함
  - 너무 무거움 그에비해 속도도 잘 안나와서 별로
- ### [tcocr](https://github.com/rsommerfeld/trocr)
  - 손글씨에 최적화 되어 있는 모델
  - 범용성이 떨어지기도 하고 
  - 사용자가 적어서 커뮤니티가 잘 활성화가 안되어 있음
    - 트러블 슈팅에 어려움이 따를것으로 예상됨
- ### [doctr](https://github.com/mindee/doctr)
  - 이 역시 딥러닝 기반, 상당히 무거움
    - 똑같이 딥러닝 기반이면 EasyOCR보다 나은것이 없음



- #### 결론: 여러모로 EasyOCR만한게 없는듯 이걸로 가는게 젤 괜찮을듯