1. member
```
CREATE TABLE public.member (
    -- 회원의 고유 ID (기본 키)
    member_id BIGSERIAL PRIMARY KEY,
    -- 로그인 ID (기존 member 테이블의 PK였으나, 이제는 고유 제약 조건으로 변경)
    login_id VARCHAR(50) NOT NULL UNIQUE,
    -- 회원 이름
    name VARCHAR(100) NOT NULL,
    -- 비밀번호
    password VARCHAR(255) NOT NULL,
    -- 데이터 생성일시
    created_at TIMESTAMP NULL DEFAULT NOW(),
    -- 관리자 여부 ('Y' 또는 'N')
    admin_yn VARCHAR(1) NULL DEFAULT 'N'::CHARACTER VARYING,
    -- 데이터 생성자 ID
    insert_id VARCHAR(50) NULL,
    -- 데이터 최종 수정자 ID
    update_id VARCHAR(50) NULL,
    -- 데이터 최종 수정일시
    modified_at TIMESTAMP NULL DEFAULT NOW()
);

-- 테이블에 대한 설명 추가
COMMENT ON TABLE public.member IS '회원 정보를 저장하는 테이블';
COMMENT ON COLUMN public.member.member_id IS '회원 고유 ID';
COMMENT ON COLUMN public.member.login_id IS '로그인 ID (고유)';
COMMENT ON COLUMN public.member.name IS '회원 이름';
COMMENT ON COLUMN public.member.password IS '비밀번호';
COMMENT ON COLUMN public.member.created_at IS '데이터 생성일시';
COMMENT ON COLUMN public.member.admin_yn IS '관리자 여부 (Y/N)';
COMMENT ON COLUMN public.member.insert_id IS '데이터 생성자 ID';
COMMENT ON COLUMN public.member.update_id IS '데이터 최종 수정자 ID';
COMMENT ON COLUMN public.member.modified_at IS '데이터 최종 수정일시';
```

2. goods
```
CREATE TABLE public.goods (
    -- 상품의 고유 ID (기본 키)
    goods_id BIGSERIAL PRIMARY KEY,
    -- 상품명
    goods_name VARCHAR(255) NOT NULL,
    -- 모바일용 상품명
    mobile_goods_name VARCHAR(255) NOT NULL,
    -- 원산지
    origin VARCHAR(255) NOT NULL,
    -- 판매 가격
    sales_price BIGINT NOT NULL,
    -- 구매 가격
    buy_price BIGINT NOT NULL,
    -- 데이터 생성일시
    insert_at TIMESTAMP NULL DEFAULT NOW(),
    -- 데이터 생성자 ID (member 테이블의 login_id 참조 가능)
    insert_id VARCHAR(50) NULL,
    -- 데이터 최종 수정일시
    modified_at TIMESTAMP NULL DEFAULT NOW(),
    -- 데이터 최종 수정자 ID (member 테이블의 login_id 참조 가능)
    update_id VARCHAR(50) NULL,
    -- AI체크여부
    ai_check_yn VARCHAR(1) NOT NULL,
    lgroup varchar(2) NULL,
    mgroup varchar(2) NULL,
    sgroup varchar(2) NULL,
    dgroup varchar(2) NULL
);

-- 테이블에 대한 설명 추가
COMMENT ON TABLE public.goods IS '상품 정보를 저장하는 테이블';
COMMENT ON COLUMN public.goods.goods_id IS '상품 고유 ID';
COMMENT ON COLUMN public.goods.goods_name IS '상품명';
COMMENT ON COLUMN public.goods.mobile_goods_name IS '모바일용 상품명';
COMMENT ON COLUMN public.goods.sales_price IS '판매 가격';
COMMENT ON COLUMN public.goods.buy_price IS '구매 가격';
COMMENT ON COLUMN public.goods.insert_at IS '데이터 생성일시';
COMMENT ON COLUMN public.goods.insert_id IS '데이터 생성자 ID';
COMMENT ON COLUMN public.goods.modified_at IS '데이터 최종 수정일시';
COMMENT ON COLUMN public.goods.update_id IS '데이터 최종 수정자 ID';
COMMENT ON COLUMN public.goods.origin IS '원산지';
COMMENT ON COLUMN public.goods.ai_check_yn IS 'AI체크여부';
COMMENT ON COLUMN public.goods.lgroup IS '대분류';
COMMENT ON COLUMN public.goods.mgroup IS '중분류';
COMMENT ON COLUMN public.goods.sgroup IS '소분류';
COMMENT ON COLUMN public.goods.dgroup IS '세분류';
```
3. files
```
-- public.files 테이블을 생성합니다.
CREATE TABLE public.files (
    /*파일의 고유 ID, 자동으로 1씩 증가합니다. (bigserial은 bigint + auto-increment)*/
    files_id BIGSERIAL PRIMARY KEY,

    /*대표사진여부*/
    representative_yn VARCHAR(1) NOT NULL default '0',

    /*파일타입(파일:1, 태그:2)*/
    file_type VARCHAR(1) NOT NULL default '1',

    /*파일이 저장된 후 웹에서 접근 가능한 경로입니다. (예: /uploads/image.jpg)*/
    file_path VARCHAR(512) NOT NULL,
    
    -- 사용자가 업로드한 원본 파일의 이름입니다.
    file_name VARCHAR(255) NOT NULL,
    
    -- 이 파일이 어떤 상품에 속해있는지를 나타내는 외래 키입니다.
    goods_id BIGINT NOT NULL,
    
    -- 해당 레코드를 처음 생성한 사용자의 ID입니다.
    insert_id BIGINT,
    
    -- 해당 레코드를 마지막으로 수정한 사용자의 ID입니다.
    update_id BIGINT,
    
    -- 레코드 생성 시각, 기본값으로 현재 시각이 저장됩니다.
    created_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
    
    -- 레코드 수정 시각, 기본값으로 현재 시각이 저장됩니다.
    modified_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
    
    -- 외래 키 제약조건: goods_id는 public.goods 테이블의 goods_id를 참조합니다.
    -- 만약 참조하는 상품이 삭제되면, 관련된 파일 정보도 함께 삭제됩니다 (ON DELETE CASCADE).
    CONSTRAINT fk_goods
        FOREIGN KEY(goods_id) 
        REFERENCES public.goods(goods_id)
        ON DELETE CASCADE
);

-- 검색 성능 향상을 위해 goods_id에 인덱스를 생성합니다.
CREATE INDEX idx_files_goods_id ON public.files(goods_id);

-- 테이블과 컬럼에 대한 주석(설명)을 추가합니다.
COMMENT ON TABLE public.files IS '상품에 첨부된 파일 정보를 저장하는 테이블';
COMMENT ON COLUMN public.files.files_id IS '파일 고유 ID';
COMMENT ON COLUMN public.files.representative_yn IS '대표사진 여부';
COMMENT ON COLUMN public.files.file_path IS '웹 접근 가능 파일 경로';
COMMENT ON COLUMN public.files.file_name IS '원본 파일 이름';
COMMENT ON COLUMN public.files.goods_id IS '연관된 상품의 ID (FK)';
COMMENT ON COLUMN public.files.insert_id IS '생성자 ID';
COMMENT ON COLUMN public.files.update_id IS '수정자 ID';
COMMENT ON COLUMN public.files.created_at IS '생성 시각';
COMMENT ON COLUMN public.files.modified_at IS '수정 시각';
COMMENT ON COLUMN public.files.file_type IS '파일 타입 (1: 파일, 2: 태그)';
```

4. 상품 검수 결과 테이블 생성
```
CREATE TABLE inspection_history (
    inspection_id BIGSERIAL PRIMARY KEY,  -- 검수 내역 고유 ID (자동 증가)
    goods_id BIGINT NOT NULL,             -- 상품 ID
    inspection_date timestamptz NOT NULL DEFAULT CURRENT_DATE, -- 검수 일자 (기본값: 현재 날짜)
    is_approved VARCHAR(1) NOT NULL,      -- 검수 성공 여부 ('Y': 성공, 'C': 검수 전, 'N': 실패)
    failure_code VARCHAR(1),              -- 실패 코드 (1:정보 불일치, 2:오탈자, 3:이미지 불일치, 4:금칙어, 9:기타)
    failure_reason VARCHAR(1000),         -- 실패 사유
    inspector_id varchar(20)               -- 검수자 ID
);

-- 테이블 및 컬럼에 대한 설명 추가
COMMENT ON TABLE inspection_history IS '상품 검수 결과 이력을 저장하는 테이블';
COMMENT ON COLUMN inspection_history.inspection_id IS '검수 내역의 고유 식별자 (자동 생성)';
COMMENT ON COLUMN inspection_history.goods_id IS '검수를 받은 상품의 고유 ID (goods 테이블 참조)';
COMMENT ON COLUMN inspection_history.inspection_date IS '검수를 수행한 날짜';
COMMENT ON COLUMN inspection_history.is_approved IS '검수 통과 여부 (Y: 성공, C: 검수 전, N: 실패)';
COMMENT ON COLUMN inspection_history.failure_code IS '검수 실패 시의 원인 분류 코드';
COMMENT ON COLUMN inspection_history.failure_reason IS '검수 실패에 대한 상세한 설명';
COMMENT ON COLUMN inspection_history.inspector_id IS '검수를 수행한 AI';
```

5. 금칙어 테이블 생성 (고유 ID를 기본 키로 사용)
```
CREATE TABLE forbidden_words (
    forbidden_word_id BIGSERIAL PRIMARY KEY, -- 금칙어 정책의 고유 식별자 (자동 증가)
    word VARCHAR(100) NOT NULL,            -- 금칙어
    company_code VARCHAR(6),             -- 적용 대상 업체 코드 (NULL이면 전체 적용)
    start_date DATE NOT NULL DEFAULT CURRENT_TIMESTAMP,            -- 적용 시작일
    end_date DATE NOT NULL,                       -- 적용 종료일 (NULL이면 영구 적용)
    reason VARCHAR(255),                 -- 금칙어 지정 사유
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP, -- 레코드 생성일시
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,  -- 레코드 수정일시
    lgroup VARCHAR(2),
    mgroup VARCHAR(2),
    sgroup VARCHAR(2),
    dgroup VARCHAR(2)
);

-- 테이블 및 컬럼에 대한 설명 추가
COMMENT ON TABLE forbidden_words IS '상품 등록 및 수정 시 사용할 수 없는 단어를 관리하는 테이블';
COMMENT ON COLUMN forbidden_words.forbidden_word_id IS '각 금칙어 정책을 식별하는 고유 ID';
COMMENT ON COLUMN forbidden_words.word IS '금지된 단어 또는 문구';
COMMENT ON COLUMN forbidden_words.company_code IS '특정 업체에만 적용될 경우의 업체 식별 코드. NULL일 경우 모든 업체에 적용.';
COMMENT ON COLUMN forbidden_words.start_date IS '이 금칙어 정책이 효력을 발휘하기 시작하는 날짜';
COMMENT ON COLUMN forbidden_words.end_date IS '이 금칙어 정책이 만료되는 날짜. NULL 값은 영구적으로 적용됨을 의미.';
COMMENT ON COLUMN forbidden_words.reason IS '해당 단어가 금칙어로 지정된 이유나 근거 (예: 관련 법규, 내부 정책 등)';
COMMENT ON COLUMN forbidden_words.created_at IS '해당 레코드가 생성된 시점';
COMMENT ON COLUMN forbidden_words.updated_at IS '해당 레코드가 마지막으로 수정된 시점';
COMMENT ON COLUMN forbidden_words.lgroup IS '상품 대분류 기준. NULL일 경우 전체적용';
COMMENT ON COLUMN forbidden_words.mgroup IS '상품 중분류 기준. NULL일 경우 전체적용';
COMMENT ON COLUMN forbidden_words.sgroup IS '상품 소분류 기준. NULL일 경우 전체적용';
COMMENT ON COLUMN forbidden_words.dgroup IS '상품 세분류 기준. NULL일 경우 전체적용';

-- 데이터 검색 성능 향상을 위해 자주 사용될 컬럼에 인덱스(Index) 생성
CREATE INDEX idx_forbidden_words_date_range ON forbidden_words (start_date, end_date);
CREATE INDEX idx_forbidden_words_word ON forbidden_words (word);
```


6. 카테고리
```
CREATE TABLE category (
    category_id SERIAL,
    level INT NOT NULL,  -- 1: lgroup, 2: mgroup, ...
    code VARCHAR(2) NOT NULL,
    name VARCHAR(255),
    parent_code VARCHAR(6) -- 상위 카테고리 코드 (lgroup의 경우 NULL)
);

-- 테이블 및 컬럼에 대한 설명 추가
COMMENT ON TABLE category IS '상품의 카테고리를 관리하는 테이블';
COMMENT ON COLUMN category.category_id IS '카테고리를 식별하는 고유 ID';
COMMENT ON COLUMN category.level IS '카테고리 레벨(대분류:1, 중분류:2, 소분류:3, 세분류:4)';
COMMENT ON COLUMN category.code IS '카테고리 코드';
COMMENT ON COLUMN category.name IS '카테고리 정의';
COMMENT ON COLUMN category.parent_code IS '카테고리 상위레벨의 코드';

ALTER TABLE public.category
ADD CONSTRAINT category_pk PRIMARY KEY (category_id);

CREATE INDEX idx_category_level_code ON public.category ("level", code);
CREATE INDEX idx_category_parent_level_code ON public.category (parent_code, "level", code);
```

7. 배치테이블
```
CREATE TABLE goods_batch_request (
    request_id BIGSERIAL PRIMARY KEY, -- 각 요청 건의 고유 ID (자동 증가)
    batch_job_id VARCHAR(255) NOT NULL, -- 동일한 ZIP 파일에서 온 요청들을 묶는 ID
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING', -- 처리 상태 (PENDING, PROCESSING, COMPLETED, FAILED)
    goods_code VARCHAR(10),
    goods_name VARCHAR(255),
    mobile_goods_name VARCHAR(255),
    sale_price NUMERIC(19, 2),
    buy_price NUMERIC(19, 2),
    goods_info TEXT,
    image_html TEXT,
    representative_file VARCHAR(512), -- 대표 이미지 파일의 실제 저장 경로
    lgroup VARCHAR(10),
    lgroup_name VARCHAR(50),
    mgroup VARCHAR(10),
    mgroup_name VARCHAR(50),
    sgroup VARCHAR(10),
    sgroup_name VARCHAR(50),
    dgroup VARCHAR(10),
    dgroup_name VARCHAR(50),
    inspection_status VARCHAR(20), -- 점검 결과 (COMPLETED, FAILED)
    error_message TEXT, -- 실패 시 에러 메시지
    retries INT DEFAULT 0, -- 재시도 횟수
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP, -- 요청 생성 시각
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP  -- 마지막 업데이트 시각
);

-- 빠른 조회를 위한 인덱스 생성
CREATE INDEX idx_goods_batch_request_created_at ON public.goods_batch_request (created_at);
CREATE INDEX idx_goods_batch_request_status ON goods_batch_request(status, goods_code);

-- 코멘트
-- 테이블 설명 추가
COMMENT ON TABLE public.goods_batch_request IS '상품 일괄 등록 요청 데이터를 임시 저장하는 테이블';

-- 컬럼 설명 추가
COMMENT ON COLUMN public.goods_batch_request.request_id IS '요청 건의 고유 ID';
COMMENT ON COLUMN public.goods_batch_request.batch_job_id IS '동일한 ZIP 파일에서 온 요청들을 묶는 배치 작업 ID';
COMMENT ON COLUMN public.goods_batch_request.goods_code IS '상품 코드';
COMMENT ON COLUMN public.goods_batch_request.goods_name IS '상품명';
COMMENT ON COLUMN public.goods_batch_request.mobile_goods_name IS '모바일용 상품명';
COMMENT ON COLUMN public.goods_batch_request.sale_price IS '판매 가격';
COMMENT ON COLUMN public.goods_batch_request.buy_price IS '구매 가격';
COMMENT ON COLUMN public.goods_batch_request.goods_info IS '상품 상세 정보';
COMMENT ON COLUMN public.goods_batch_request.image_html IS '상품 이미지 HTML';
COMMENT ON COLUMN public.goods_batch_request.representative_file IS '대표 이미지 파일 경로';
COMMENT ON COLUMN public.goods_batch_request.lgroup IS '대분류 코드';
COMMENT ON COLUMN public.goods_batch_request.lgroup_name IS '대분류명';
COMMENT ON COLUMN public.goods_batch_request.mgroup IS '중분류 코드';
COMMENT ON COLUMN public.goods_batch_request.mgroup_name IS '중분류명';
COMMENT ON COLUMN public.goods_batch_request.sgroup IS '소분류 코드';
COMMENT ON COLUMN public.goods_batch_request.sgroup_name IS '소분류명';
COMMENT ON COLUMN public.goods_batch_request.dgroup IS '세분류 코드';
COMMENT ON COLUMN public.goods_batch_request.dgroup_name IS '세분류명';
COMMENT ON COLUMN public.goods_batch_request.error_message IS '실패 시 에러 메시지';
COMMENT ON COLUMN public.goods_batch_request.retries IS '재시도 횟수';
COMMENT ON COLUMN goods_batch_request.status IS '처리 상태: PENDING(대기), PROCESSING(처리중), COMPLETED(완료), FAILED(실패)';
COMMENT ON COLUMN goods_batch_request.inspection_status IS '점검 결과: COMPLETED(완료), FAILED(실패)';
COMMENT ON COLUMN public.goods_batch_request.created_at IS '요청 생성 시각';
COMMENT ON COLUMN public.goods_batch_request.updated_at IS '마지막 업데이트 시각';
```


8. 배치 데이터 인입 테이블
```
create table goods_batch_in (
	yyyymmdd varchar(8) not null,
	created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
	modified_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
	use_yn varchar(1) default 'Y' not null,
	status varchar(7) not null,
	PRIMARY KEY (yyyymmdd, use_yn, created_at)
);


-- 코멘트
-- 테이블 설명 추가
COMMENT ON TABLE public.goods_batch_in IS 'goods_batch_request 테이블에 데이터 입력완료 여부 테이블(daily)';

-- 컬럼 설명 추가
COMMENT ON COLUMN public.goods_batch_in.yyyymmdd IS '요청일자';
COMMENT ON COLUMN public.goods_batch_in.created_at IS '요청 생성 시각';
COMMENT ON COLUMN public.goods_batch_in.created_at IS '요청 수정 시각';
COMMENT ON COLUMN public.goods_batch_in.use_yn IS '사용여부';
COMMENT ON COLUMN public.goods_batch_in.status IS '상태값(PENDING:시작, SUCCESS:성공종료)';
```