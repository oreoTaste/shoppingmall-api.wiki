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
    update_id VARCHAR(50) NULL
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

