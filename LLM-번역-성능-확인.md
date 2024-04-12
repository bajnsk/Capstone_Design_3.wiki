### polyglot-ko 1.3B 모델
- 5GB정도
- 인퍼런스 2초쯤 걸림
- CPU인퍼런스 52초쯤 걸림

### polyglot-ko 3.8B 모델
- 15GB

### polyglot-ko 3.8B 모델 8bit quantization
- 4.5GB !!

### polyglot-ko 3.8B 모델 4bit quantization
- 3GB !!
- 이건 확실히;;; 안될듯

### polyglot-ko 5.8B 모델
- 22.5GB
- 16GB를 넘어버리면 나중에 서빙을 못함;; 이건 못씀

### polyglot-ko 5.8B 모델 8bit quantization
- 6.5GB
- 봤는데 괜찮음

### polyglot-ko 5.8B 모델 4bit quantization
- 4.1GB
- 아주 괜찮음! 오히려 같은 모델 8bit보다 괜찮을지도?

### polyglot-ko 12.8B 모델 8bit quantization
- 13.3GB
- 해봣는데 개별로;;;

### polyglot-ko 12.8B 모델 4bit quantization
- 7GB
- 별로.. 그냥 12.8B는 안가는게 나을듯

### KoAlpaca-Polyglot-5.8B모델 8bit quantization
- 6.5GB
- ㄴㄴ 별로

### KoAlpaca-Polyglot-5.8B모델 8bit quantization
- 4.1GB
- 역시 별로

### KoAlpaca모델 8bit quantization (7B)
- 8GB
- 그럭저럭

### KoAlpaca모델 4bit quantization (7B)
- 3.3GB
- 그럭저럭

### llama2-ko 7B모델 8bit quantization 
- 8GB
- 그럭저럭

## 볼만한거

### Polyglot 3.8B

<img width="945" alt="polyglot-ko 3 8B" src="https://github.com/bajnsk/Capstone_Design_3/assets/52832716/d0dc87e5-ab29-426f-88a3-96ce2806bad4">

<b>

### Polyglot 5.8B 8bit quantization

<img width="1006" alt="polyglot-ko 5 8B 8bit" src="https://github.com/bajnsk/Capstone_Design_3/assets/52832716/8bdbff75-c5fd-4540-8a26-98eaa3acc3fa">

<b>

### Polyglot 5.8B 4bit quantization

<img width="1024" alt="polyglot-ko 5 8B 4bit" src="https://github.com/bajnsk/Capstone_Design_3/assets/52832716/b97bb673-55b7-49db-b492-9c745a442b97">

<b>

### KoAlpaca 7B 8bit quantization

<img width="1047" alt="koalpaca 7B 8bit" src="https://github.com/bajnsk/Capstone_Design_3/assets/52832716/fdfa9019-323e-43b7-9b0b-a3bd6b5d016a">

<b>

### llama2-ko 7B 8bit quantization

<img width="1029" alt="llama2-ko 7B모델 8bit quantization " src="https://github.com/bajnsk/Capstone_Design_3/assets/52832716/1bddedb4-c5e5-4d1f-b04a-71bf50276f6c">

<b>

### llama2-ko 7B 4bit quantization

<img width="986" alt="llama2-ko 7B모델 4bit quantization " src="https://github.com/bajnsk/Capstone_Design_3/assets/52832716/6eda159c-dcd1-46f1-b99d-e85f8d52cc65">


***

## 4월 5일 추가 

### Mistral 7B 

- [데이터 공개가 안되어 있어서 멀티링궐인지 확인이 어려움](https://huggingface.co/mistralai/Mistral-7B-v0.1/discussions/8)
  - 그래도 그럭저럭 한국어를 하긴 함. 한국어 데이터가 있었던것 같음
- 7B라서 4bit quantization 이 필요하지 않을까
- [프롬프트 템플릿](https://www.promptingguide.ai/models/mistral-7b)
- 역시 8bit quant 는 너무 느림 20초 쯤 걸림 램도 11기가쯤 먹음
- 아래 인퍼런스 결과
- 결론: 못씀
<img width="1006" alt="스크린샷 2024-04-12 오후 5 38 12" src="https://github.com/bajnsk/Capstone_Design_3/assets/52832716/c936e56c-2def-4606-97a0-1814e729a848">

### Mistral 7B instruction 

- 대화와 QA에 특화된 모델
- ㅎㅎ;; 탈락
- 그냥 학습된 한국어 데이터양이 절대적으로 적은게 아닐까 싶다.

<img width="966" alt="스크린샷 2024-04-12 오후 5 48 33" src="https://github.com/bajnsk/Capstone_Design_3/assets/52832716/2fd68771-1a19-4a33-aeb0-e82946062696">

### Gemma 2B

- 2B라서 16bit 로 사용
- 학습데이터: primarily-English data from web documents, mathematics, and code 라고함
- 한국어 데이터 몇몇개 안들어가 있을 것 같음
- [프롬프트 템플릿](https://www.promptingguide.ai/models/gemma)
- 못씀 확실한 multilingual 모델을 찾아보자
<img width="999" alt="스크린샷 2024-04-12 오후 6 04 31" src="https://github.com/bajnsk/Capstone_Design_3/assets/52832716/f831aff6-1fd7-4628-b74c-63fbe467a3a9">

### NLLB 3.3B

- Meta에서 발표한 모델 '소외된 언어는 없다' 라는 뜻(no language left behind)
- 번역에 특화된 모델, 그냥 translation모델
- 충격적일정도로 잘한다;;
- 이제까지 뭘 했나 싶다...
- 심지어 600M distill모델도 제공한다...

<img width="946" alt="스크린샷 2024-04-12 오후 6 22 13" src="https://github.com/bajnsk/Capstone_Design_3/assets/52832716/da6a4fbf-6c22-4ad0-b58a-ce2532311e52">
