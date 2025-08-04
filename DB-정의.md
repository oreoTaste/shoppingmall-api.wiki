1. member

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


2. goods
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
    ai_check_yn VARCHAR(1) NOT NULL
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

3. files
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

