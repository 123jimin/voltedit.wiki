KSON은 [@m4saka](https://github.com/m4saka)씨가 제작중인 [k-shoot mania 2](https://github.com/m4saka/kshootmania-v2)에 쓰일 파일 포맷으로, KSH의 문제점을 해결하고, k-shoot mania 2에 새 기능을 넣을 수 있게 하기 위함을 목표로 설계되고 있습니다.

KSON 및 k-shoot mania 2 모두 현재 매우 이른 단계의 개발이 진행 중이기 때문에, 이 문서에 적힌 내용은 언제든지 변경될 수 있습니다. 자세한 사항은 [KSON 논의 스레드](https://github.com/m4saka/kshootmania-v2/issues/1) 및 [최신 KSON 스펙](https://gist.github.com/m4saka/a89594a17dc9422d75e01998bcfd2722) 등을 참고 해 주세요. 이 문서에 적은 내용도 저 링크들의 내용을 기반으로 정리한 것입니다.

## 왜 KSH를 안 쓰죠?
KSH 포맷은 오래 전 k-shoot mania가 처음 개발될 때부터 사용된 포맷으로, 다음과 같은 문제점이 존재합니다.
* **읽는 데 시간이 오래 걸립니다.**
    * 한 줄이 한 틱에 대응되기 때문에, 노트 수가 적어도 파일 크기가 커집니다.
    * 직각 노브가 많으면 KSH 구현 문제로 인해 32분박이 포함된 마디가 많아집니다. 이로 인해 파일 크기가 더더욱 커집니다.
* **구현이 복잡합니다.**
    * 버전 별로 조금씩 구현이 다릅니다.
    * 공개된 스펙 문서가 존재하지 않았습니다.
    * 파서를 직접 작성하여야 합니다.
* **인자 이름이 일관적이지 못합니다.**
    * `chokkakuvol=` (직각 볼륨), `m=`, `o=`, ...
* **유니코드 호환성 문제가 존재합니다.**
    * 현재 쓰이는 인코딩은 BOM 있는 UTF-8이지만, 구 버전은 시스템 로케일에 따라 달랐습니다.
* **32분박 이하의 대각선 노브를 구현할 수 없습니다.**
    * 32분박 이하 대각선 노브는 직각 노브로 인식이 됩니다.
* **192분박 및 그 약수 분박만이 지원됩니다.**
    * 5분박 및 7분박은 구현할 수 없습니다. (BPM을 늘리는 꼼수를 쓰지 않는 이상)
* **연출 기능이 빈약합니다.**
    * 일부 채보는 버그를 이용한 연출을 사용합니다.

## KSON의 개선점
현재까지 정해진 KSON 스펙 및 스레드 대화를 기반으로, 다음과 같이 KSON (및 k-shoot mania 2)이 기존 KSH (및 k-shoot mania) 대비 어떻게 개선되었는지에 대한 목록을 만들 수 있습니다.

* **파일 크기가 줄어듭니다.**
    * 474kB의 `.ksh` 파일을 `.kson`으로 변환하면 파일 크기가 134kB로 줄어듭니다.
* **구현이 간단합니다.**
    * JSON을 기반으로 하여서 읽고 쓰는 것이 간단합니다.
    * KSON 표준 스펙 문서가 공개되어 있습니다.
    * 각 속성 이름이 일관성 있게 지어져 있습니다.
* **임의의 노트/레이저 등을 표현할 수 있습니다.**
    * 몇 분박까지 노트를 둘 수 있는지에 대한 제한이 없습니다.
    * 32분박 이하 대각선 노브의 구현이 가능합니다.
    * 베지어 커브를 사용한, 완전히 매끄러운 곡선 노브가 지원됩니다.
* **연출 기능이 매우 강화되었습니다.**
    * 노트가 내려오는 레인과 판정선에 따로 카메라 효과를 줄 수 있습니다.
    * 카메라 효과 템플릿을 만들어, 같은 효과를 여러 번 사용하는 것이 가능해집니다.
    * 변속 이외의 스크롤 효과 변화를 별도로 지정할 수 있습니다. 음수로도 지정 가능합니다.
    * BMS와 같이 레이어를 추가할 수 있어, I MXM과 같은 효과도 구현 가능해집니다.
        * 아직 구체적인 스펙은 확정되지 않았으나, 3D 효과를 주는 것도 구상중인 듯 합니다.
* **각종 커스터마이징이 가능합니다.**
    * 난이도 이름을 원하는 대로 지을 수 있습니다.
    * 곡 제목, 작곡가의 로마자 표기를 저장할 수 있습니다.
        * 곡 제목의 언어를 지정하여, 해당 언어 사용자가 아니면 로마자로 표시되게 할 수도 있습니다.
* **모듈화가 되어 있습니다.**
    * 메타데이터, 연출 정보, 변속/변박 정보, 노트 정보가 분리되어 있습니다.
    * `GraphPoint`를 사용하여, 카메라 각도, 스크롤 속도등이 레이저와 동일한 방식으로 표현 가능합니다.
        * 곡선 노브와 같은 방식을 이용해 ease-in, ease-out 효과를 노가다 없이 구현할 수 있습니다.
    * 이펙트 처리 방식이 통합되어, 다양한 조합의 연출이 가능해집니다.
        * BT 노트에 오디오 샘플 효과를 넣어, BT 키음 구현을 할 수 있습니다.
        * BT 혹은 FX 노트에 카메라 효과를 넣어, 키를 누르면 화면이 들썩이게 할 수 있습니다.
        * 임의의 장소에 오디오 샘플 효과를 넣어, 아무것도 없는 구간에 효과를 줄 수도 있습니다.
* **확장성이 뛰어납니다.**
    * 실험 기능 등을 위한 `impl` 필드가 존재합니다.
    * `note` 등의 구조가 유연하여, 타 게임에도 적용이 가능합니다.

## KSON 구조
이 단락은 기술적인 내용으로, KSON 파일이 어떻게 구성되어 있는지와 그 이유 등에 대해 서술합니다.
즉, KSON 포맷 문서의 한국어 해설서라고 보면 됩니다.

### 개요
KSON은 다음과 같은 이유로 JSON을 기반으로 한 포맷을 사용합니다.
* 크기가 작음
* 별도 프로그램 없이 사람 손으로 편집 가능
* BMSON같은 선례가 존재함

실제로 KSON은 처음엔 BMSON와 많이 비슷한 형태였으나, 논의가 진행되고 시간이 지나면서 세부적인 구조는 많이 달라졌습니다. 

### 메인 구조
KSON 파일은 하나의 JSON dictionary로, 다음과 같이 하나의 kson 타입 오브젝트로 구성되어 있습니다.
```
dictionary kson {
    string        version;     // kson 버전
    MetaInfo      meta;        // meta data, e.g. title, artist, ...
    BeatInfo      beat;        // beat-related data, e.g. bpm, time signature, ...
    GaugeInfo?    gauge;       // gauge-related data
    NoteInfo?     note;        // notes on each lane
    AudioInfo?    audio;       // audio-related data
    CameraInfo?   camera;      // camera-related data
    BgInfo?       bg;          // background-related data
    ClientList?   impl;        // implementation-dependent options for each client
}
```

* `version`은 `"1.0.0"`과 같은 시맨틱 버전을 사용합니다.
    * 현재 버전은 정해지지 않았으나, 스펙이 갱신되면 `"0.1.0"`이 될 예정입니다.

`MetaInfo meta;`는 dictionary에 key가 `meta`이고, value가 `MetaInfo` 타입의 객체인 필드가 존재해야 된다는 것을 뜻하며,
`BgInfo? bg;`는 해당 필드가 존재하지 않아도 된다는 것을 뜻합니다.

즉, 제일 간단한 `.kson` 채보는 다음과 같습니다.
`beat.bpm`에 빈 배열이 오면 곤란하기 때문에, 임의로 항목 하나를 넣었습니다.
```
{
  "version": "",
  "meta": {"title":"", "artist": "", "chart_author": "", "difficulty": {"idx": 0}, "level": 1},
  "beat": {"bpm": [{"y":0,"v":1}]}
}
```

JSON은 위와 같이 key값에 따옴표를 적어줘야 하고, 적지 않으면 올바르지 않습니다.
하지만, JSON 오브젝트를 간단하게 표시하기 위해 앞으로 key값의 따옴표는 생략하겠습니다.

#### 기본값에 대해
* `int foo;`는 `foo`가 존재해야 되는 값이라는 의미입니다.
* `int? foo;`는 `foo`가 존재하지 않아도 된다는 의미입니다.
* `int foo=42;`는 `foo`가 존재해야 되지만, 값을 지정하지 않거나 `null`로 지정하면 기본값 `42`로 자동 지정된다는 것을 의미합니다.

#### 자주 쓰이는 데이터
채보 상의 특정 지점 또는 구간을 나타내는 `Interval`은 다음과 같이 정의됩니다.
```
dictionary Interval {
    unsigned long y;     // 위치 (펄스값)
    unsigned long l = 0; // 길이 (펄스값)
}
```

여기서 "펄스값"은, 채보 상의 타이밍을 지정해주는 정수값입니다.
이 값에 대해서는 아래 "박자" 단락에서 설명하겠습니다.

시점에 따라 임의의 데이터를 저장하는 `ByPulse<T>`는 다음과 같이 정의됩니다.
```
dictionary ByPulse<T> {
    unsigned long y; // 위치 (펄스값)
    T? v;
}
```

이것은, 해당 타입의 객체가 `{y: 펄스값, v: x}`와 같은 형식을 띄며, `x`의 타입이 `T`여야 된다는 뜻입니다.

#### KSH 호환 데이터
KSH로 나타낼 수 있는 정보 등 일부는 여러 이유로 인해 KSON으로 나타내지 못합니다.
* 곡 및 작곡가 이름을 이미지로 표현할 수 있게하는 `title_img` 및 `artist_img`
    * SDVX 구동기 및 스킨에 따라 해당 기능을 구현할 수 없는 경우가 존재
* 직각 레이저에 따라 이펙트 음량을 조정할 지 여부를 나타내는 `chokkakuautovol`
    * KSON으로는 다른 방식으로 표현 가능하기 때문에 불필요
* `m`을 통해 레이저 및 FX 이펙트 음원 지정
    * k-shoot mania에서 레이저 및 FX 이펙트를 직접 구현 가능하게 됨에 따라 불필요해짐


### 메타데이터
`MetaInfo` 타입은 다음과 같이 정의됩니다.

```
dictionary MetaInfo {
    string          title;                 // 곡의 제목입니다.
    string?         title_translit;        // 곡의 제목을 로마자로 표시한 것입니다.
    string?         subtitle;              // CD 제목이나 음악 장르같은, 부제목입니다.
    string          artist;                // 곡의 작곡가입니다.
    string?         artist_translit;       // 곡의 작곡가를 로마자로 표시한 것입니다.
    string          chart_author;          // 채보 제작자입니다.
    DifficultyInfo  difficulty;            // 곡의 난이도입니다.
    unsigned int    level;                 // 1과 20 사이의 곡의 레벨을 나타냅니다.
    string?         disp_bpm;              // 선곡 화면에서 표시할 곡의 BPM입니다. (0-9, "-", "."만 사용 가능)
                                           // 지정되지 않았다면, `beat.bpm`의 첫 번째 값이 사용됩니다.
    double?         std_bpm;               // 하이스피드의 기준이 되는 곡의 BPM이며, 최저 BPM과 최고 BPM 사이의 값이여야 합니다.
    string?         jacket_filename;       // 자켓의 파일 이름입니다.
    string?         jacket_author;         // 자켓 아티스트의 이름입니다.
    string?         information;           // 선곡 화면에서 보여질 곡의 정보입니다.
    string?         lang;                  // 곡의 제목 및 작곡가 이름의 언어를 나타냅니다.
    LegacyMetaInfo? legacy;                // KSH에서 KSON으로 변환한 채보에 대해, KSH 전용 메타데이터를 저장합니다.
    string?         ksh_version;           // KSH에서 KSON으로 변환한 채보에 대해, KSH 버전을 저장합니다.
}
```

#### 난이도 
```
dictionary DifficultyInfo {
    string?        name;        // 난이도의 이름입니다.
    string?        short_name;  // 난이도 이름의 줄임말입니다.
    unsigned char  idx;         // 난이도의 인덱스입니다.
}
```

#### KSH 호환 데이터

### 박자
### 노트 및 레이저
### 카메라
### 레이어