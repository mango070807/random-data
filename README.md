# random-data
# ==============================================================================
# CONNECT WONJU - AI Engine Build v0.6 (Detailed Data Generator)
# 담당 개발자: 프로 제미니
# 역할: 급여, 학력, 복리후생 등 상세 정보를 포함한 실제 수준의 채용 공고 5,000개 생성
# ==============================================================================

import random
import json
from datetime import datetime, timedelta

# --- 데이터 생성에 필요한 기본 요소들 확장 ---

# 1. 회사 이름, 직무 카테고리 등 (v0.5.1과 유사)
COMPANY_PREFIXES = ['원주', '강원', '미래', '스마트', '대한', '글로벌', '케이', '나이스']
COMPANY_CORES = [
    '테크', '솔루션', '시스템', '헬스케어', '데이터', '모빌리티', '에너지', '게임즈',
    'F&B', '유통', '바이오', '금융', '컨설팅', '제약', '로지스틱스'
]
COMPANY_SUFFIXES = ['(주)', '']
JOB_CATEGORIES = {
    'IT/개발': { 'weight': 20, 'titles': ['주니어 백엔드 개발자', '신입 프론트엔드 개발자', 'AI 모델 엔지니어', '모바일 앱 개발자(Android/iOS)', 'DevOps 엔지니어'], 'skills': ['Python', 'Java', 'Spring', 'React', 'Vue.js', 'SQL', 'AWS', 'Docker', 'Git'], 'majors': ['컴퓨터공학', '소프트웨어공학', '정보통신공학'] },
    '경영/사무': { 'weight': 20, 'titles': ['경영기획팀 신입사원', '전략기획 담당자', '총무/사무행정'], 'skills': ['MS Office', '보고서 작성', '데이터 분석', '시장 조사', '비즈니스 영어'], 'majors': ['경영학과', '경제학과', '국제통상학과'] },
    '재무/회계': { 'weight': 10, 'titles': ['재무팀 신입사원', '회계 담당자', '세무 담당자'], 'skills': ['더존 Smart A', 'SAP', 'IFRS', '재무제표 분석', '세무조정'], 'majors': ['회계학과', '세무학과', '경영학과'] },
    '마케팅/광고': { 'weight': 15, 'titles': ['콘텐츠 마케터', '퍼포먼스 마케터', '브랜드 마케터'], 'skills': ['GA4', 'SEO/SEM', '콘텐츠 기획', 'SNS 채널 운영', '광고 캠페인 기획'], 'majors': ['신문방송학과', '광고홍보학과', '경영학과'] },
    '영업/고객상담': { 'weight': 15, 'titles': ['국내영업 담당자', '기술영업(B2B)', '고객성공매니저(CSM)'], 'skills': ['커뮤니케이션 스킬', 'CRM', '제안서 작성', '영업 데이터 관리', '문제 해결 능력'], 'majors': ['상경계열 전체', '이공계열(기술영업)', '전공무관'] },
    '디자인': { 'weight': 5, 'titles': ['UI/UX 디자이너', '그래픽 디자이너', 'BX 디자이너'], 'skills': ['Figma', 'Adobe XD', 'Sketch', 'Photoshop', 'Illustrator', '프로토타이핑'], 'majors': ['디자인학과', '시각디자인과', 'UX디자인'] },
    '생산/제조': { 'weight': 10, 'titles': ['생산관리 엔지니어', '품질관리(QC) 담당자', '공정 엔지니어'], 'skills': ['CAD', 'MES', '6시그마', 'ISO9001', '공정 개선', 'SPC'], 'majors': ['산업공학과', '기계공학과', '전자공학과'] }
}
EXPERIENCE_LEVELS = ['신입', '경력', '인턴']

# 2. 상세 정보 항목을 위한 데이터 풀 정의
EDUCATION_LEVELS = ['학력무관', '초대졸 이상', '대졸 이상', '석사 이상']
EMPLOYMENT_TYPES = {'신입': '정규직', '경력': '정규직', '인턴': '인턴'}
PREFERRED_QUALIFICATIONS = ['관련 자격증 소지자', '유관업무 경험자', '동종업계 경력자', '영어 능통자', '리더십 경험자', '석/박사 학위 소지자']
BENEFITS = ['4대보험', '자유로운 연차사용', '점심제공', '성과급', '스톡옵션', '건강검진 지원', '교육비 지원', '통신비 지원', '사내 카페', '리프레시 휴가']
HIRING_PROCESSES = [
    ['서류전형', '1차 면접(실무)', '2차 면접(임원)', '최종합격'],
    ['서류전형', '온라인 코딩테스트', '1차 면접(기술)', '2차 면접(컬쳐핏)', '최종합격'],
    ['서류전형', '과제 전형', '실무진 면접', '최종합격'],
    ['서류전형', '인적성 검사', '1차 면접', '2차 면접', '신체검사', '최종합격']
]
JOB_DESCRIPTIONS = {
    'IT/개발': '자사 서비스의 신규 기능을 개발하고, 안정적인 운영을 위한 유지보수 업무를 담당합니다.',
    '경영/사무': '회사의 중장기적 성장 전략을 수립하고, 경영 효율성 증대를 위한 과제를 발굴 및 실행합니다.',
    '재무/회계': '정확한 회계 정보 산출을 위한 월/분기/연 결산을 수행하고, 각종 세무 신고 업무를 담당합니다.',
    '마케팅/광고': '데이터 기반의 마케팅 전략을 수립하고, 디지털 채널 광고 캠페인을 기획 및 운영합니다.',
    '영업/고객상담': '고객과의 장기적인 관계 구축을 통해 매출 목표를 달성하고, 신규 비즈니스 기회를 발굴합니다.',
    '디자인': '사용자 중심의 UI/UX 설계를 통해 서비스의 사용성을 개선하고, 일관된 브랜드 경험을 제공합니다.',
    '생산/제조': '안정적인 생산 계획을 수립하고, 공정 최적화를 통해 품질 및 생산성 향상을 도모합니다.'
}

# --- 데이터 생성 함수 ---

def generate_salary(exp_level):
    """경력 수준에 따라 급여 정보를 생성합니다."""
    if exp_level == '신입':
        return random.choice(['회사내규에 따름', '3,200만원 이상', '3,400만원 이상'])
    elif exp_level == '경력':
        return random.choice(['면접 후 결정', '5,000만원 이상', '업계 최고 대우'])
    else: # 인턴
        return '회사내규에 따름'

def generate_application_period():
    """접수 기간을 생성합니다. (예: 2025-09-02 ~ 2025-09-30)"""
    start_date = datetime.now() + timedelta(days=random.randint(1, 10))
    end_date = start_date + timedelta(days=random.randint(15, 30))
    return f"{start_date.strftime('%Y-%m-%d')} ~ {end_date.strftime('%Y-%m-%d')}"

def generate_job_posting():
    """하나의 상세 채용 공고 데이터를 생성합니다."""
    categories = list(JOB_CATEGORIES.keys())
    weights = [cat['weight'] for cat in JOB_CATEGORIES.values()]
    chosen_category_name = random.choices(categories, weights=weights, k=1)[0]
    category_info = JOB_CATEGORIES[chosen_category_name]

    exp_level = random.choices(EXPERIENCE_LEVELS, weights=[65, 25, 10], k=1)[0]

    # --- BUG FIX (v0.5.1) 적용 ---
    num_skills = len(category_info['skills'])
    k_skills = random.randint(min(4, num_skills), min(6, num_skills))

    # --- 신규 상세 정보 생성 ---
    return {
        'company': f"{random.choice(COMPANY_PREFIXES)} {random.choice(COMPANY_CORES)}{random.choice(COMPANY_SUFFIXES)}".strip(),
        'title': random.choice(category_info['titles']),
        'category': chosen_category_name,
        'experience_level': exp_level,
        'salary_range': generate_salary(exp_level),
        'education_level': random.choices(EDUCATION_LEVELS, weights=[10, 30, 50, 10], k=1)[0],
        'employment_type': EMPLOYMENT_TYPES[exp_level],
        'job_description': JOB_DESCRIPTIONS[chosen_category_name],
        'required_skills': random.sample(category_info['skills'], k=k_skills),
        'preferred_qualifications': random.sample(PREFERRED_QUALIFICATIONS, k=random.randint(1, 2)),
        'benefits': random.sample(BENEFITS, k=random.randint(4, 6)),
        'required_documents': ['이력서', '자기소개서'] + (['포트폴리오'] if chosen_category_name in ['IT/개발', '디자인'] else []) + (['경력기술서'] if exp_level == '경력' else []),
        'application_period': generate_application_period(),
        'hiring_process': random.choice(HIRING_PROCESSES) if chosen_category_name != 'IT/개발' else HIRING_PROCESSES[1]
    }

# --- 메인 실행 로직 ---

def main():
    """5,000개의 상세 채용 공고를 생성하고 파일에 저장합니다."""
    print(">> Build v0.6: 상세 채용 공고 5,000개 생성을 시작합니다...")

    job_postings_db = [generate_job_posting() for _ in range(5000)]

    try:
        with open('job_postings_detailed_data.py', 'w', encoding='utf-8') as f:
            f.write("# -*- coding: utf-8 -*-\n")
            f.write("# 실제 서비스 수준의 상세 정보를 포함한 5,000개 채용 공고 데이터\n")
            f.write("job_postings_db = ")
            f.write(json.dumps(job_postings_db, ensure_ascii=False, indent=4))

        print(f">> Build v0.6: 'job_postings_detailed_data.py' 파일에 {len(job_postings_db)}개 공고 저장 완료!")

        from collections import Counter
        category_counts = Counter(job['category'] for job in job_postings_db)
        print("\n>> 생성된 데이터 직무 분포:")
        for category, count in category_counts.most_common():
            print(f"- {category}: {count}건 ({(count/5000)*100:.1f}%)")

    except IOError as e:
        print(f"** 파일 저장 중 오류 발생: {e}")

if __name__ == '__main__':
    main()
