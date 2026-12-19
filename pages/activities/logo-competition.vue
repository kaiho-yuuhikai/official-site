<template>
  <div>
    <!-- Hero -->
    <section class="relative py-32 md:py-40 flex items-center justify-center overflow-hidden">
      <div class="absolute inset-0 bg-gradient-to-br from-kaiho-green-dark via-kaiho-green to-emerald-600"></div>
      <div class="absolute inset-0 opacity-10" style="background-image: url('data:image/svg+xml,%3Csvg xmlns=%22http://www.w3.org/2000/svg%22 width=%2260%22 height=%2260%22%3E%3Cpath d=%22M30 0L60 30L30 60L0 30Z%22 fill=%22none%22 stroke=%22white%22 stroke-width=%220.5%22/%3E%3C/svg%3E'); background-size: 60px 60px;"></div>
      <div class="absolute inset-0 bg-black/20"></div>
      <div class="relative z-10 text-center px-6 max-w-3xl mx-auto">
        <p class="text-xs font-bold tracking-[0.3em] uppercase text-kaiho-gold mb-4">Logo Design Competition</p>
        <h1 class="text-4xl md:text-6xl font-black text-white tracking-tight mb-4">ロゴデザインコンペ</h1>
        <p class="text-white/80 text-lg">開邦雄飛会のシンボルとなるロゴデザインを募集します</p>
        <div class="mt-8 inline-flex flex-wrap justify-center items-center gap-2">
          <span class="bg-kaiho-gold text-white text-xs font-black px-3 py-1 rounded-full tracking-wide">募集中</span>
          <span class="bg-white/15 backdrop-blur-sm text-white text-sm font-bold px-4 py-1 rounded-full">応募締切：2027年1月4日（月）</span>
        </div>
      </div>
    </section>

    <!-- 募集要項 -->
    <section class="py-24 bg-white">
      <div class="max-w-4xl mx-auto px-6 lg:px-8">
        <div class="mb-16 fade-in">
          <p class="text-xs font-bold tracking-[0.3em] uppercase text-kaiho-green mb-4">Guidelines</p>
          <h2 class="text-3xl md:text-5xl font-black tracking-tight mb-6">募集要項</h2>
          <div class="section-divider" style="margin:0"></div>
        </div>

        <div class="space-y-12 text-sm md:text-base leading-relaxed text-neutral-700">
          <!-- 1. 趣旨 -->
          <div class="fade-in">
            <h3 class="text-xl font-black text-neutral-900 mb-4">1．趣旨</h3>
            <p>開邦雄飛会では同窓会の理念や活動内容を広く発信し、認知度の向上と親しみやすいイメージの形成につなげるため、シンボルとなるロゴデザインを募集します。</p>
            <p class="mt-2">採用したロゴはウェブサイト、SNS、印刷物、広報物、イベント等で幅広く使用する予定です。</p>
          </div>

          <!-- 2. 募集内容 -->
          <div class="fade-in">
            <h3 class="text-xl font-black text-neutral-900 mb-4">2．募集内容</h3>
            <p>開邦雄飛会を象徴するロゴデザインを募集します。</p>
            <div class="mt-4 bg-kaiho-green/5 rounded-2xl p-6 border border-kaiho-green/20">
              <p class="font-bold text-kaiho-green mb-3">デザインの条件</p>
              <ul class="list-disc pl-5 space-y-1">
                <li>同窓会や開邦高校の特色を表現したデザインであること</li>
                <li>シンプルで視認性が高く、印象に残るデザインであること</li>
                <li>印刷物やSNSなど、さまざまな媒体やサイズで使用できること</li>
                <li>カラーだけでなく、モノクロでも使用可能なデザインであること</li>
                <li>応募者自身が制作した未発表のオリジナル作品であること</li>
                <li>第三者の著作権、商標権その他の権利を侵害しないこと</li>
              </ul>
            </div>
          </div>

          <!-- 3. 応募資格 -->
          <div class="fade-in">
            <h3 class="text-xl font-black text-neutral-900 mb-4">3．応募資格</h3>
            <p>開邦高校の在校生もしくは卒業生。</p>
            <p class="mt-2 text-neutral-500 text-sm">※応募点数は、1人1点までとします。</p>
          </div>

          <!-- 4. 応募方法 -->
          <div class="fade-in">
            <h3 class="text-xl font-black text-neutral-900 mb-4">4．応募方法</h3>
            <p>以下を、雄飛会のメールアドレスまで提出してください。</p>
            <p class="mt-1 text-neutral-500 text-sm">※容量が足りず添付できない場合は、別途ご相談ください。</p>
            <ul class="list-disc pl-5 space-y-1 mt-4">
              <li>ロゴデザインデータ</li>
              <li>ロゴのコンセプト・デザイン意図（最大150字）</li>
              <li>氏名（在校生は〇年、卒業生は〇期を明記）</li>
              <li>連絡先（電話番号、メールアドレス）</li>
              <li>生成AIを利用した場合は、その旨および使用したサービス・ツール名等</li>
            </ul>
            <div class="mt-4 bg-neutral-50 rounded-2xl p-6 border border-neutral-200">
              <p class="font-bold text-neutral-900 mb-3">提出データについて</p>
              <ul class="list-disc pl-5 space-y-1">
                <li>応募作品はデータ形式で提出してください。</li>
                <li>応募時のファイル形式：JPEG、PNGまたはPDF</li>
                <li>採用決定後は、AI、EPS、SVGなど、編集可能なベクターデータの提出を求める場合があります。</li>
              </ul>
            </div>
          </div>

          <!-- 5. 募集期間 -->
          <div class="fade-in">
            <h3 class="text-xl font-black text-neutral-900 mb-4">5．募集期間</h3>
            <ul class="list-disc pl-5 space-y-1">
              <li>募集開始：2026年12月8日（火）</li>
              <li>応募締切：<span class="font-bold text-kaiho-green">2027年1月4日（月）</span></li>
            </ul>
          </div>

          <!-- 6. 審査方法 -->
          <div class="fade-in">
            <h3 class="text-xl font-black text-neutral-900 mb-4">6．審査方法</h3>
            <p>審査は同窓会の選考委員会で行い、採用作品を決定します。</p>
          </div>

          <!-- 7. 賞・謝礼 -->
          <div class="fade-in">
            <h3 class="text-xl font-black text-neutral-900 mb-4">7．賞・謝礼</h3>
            <div class="grid sm:grid-cols-2 gap-4">
              <div class="rounded-2xl p-6 border-2 border-kaiho-gold bg-kaiho-gold/5">
                <p class="font-black text-neutral-900">◎大賞　1名</p>
                <p class="mt-2">雄飛会ロゴに採用。1万円分のアマゾンギフト券</p>
              </div>
              <div class="rounded-2xl p-6 border border-kaiho-green/30 bg-kaiho-green/5">
                <p class="font-black text-neutral-900">〇雄飛賞　1名</p>
                <p class="mt-2">5000円分のアマゾンギフト券</p>
              </div>
            </div>
            <p class="mt-3">を予定しています。</p>
            <p class="mt-1 text-neutral-500 text-sm">応募に伴う制作費、通信費その他の費用は、応募者の負担とします。</p>
          </div>

          <!-- 8. 結果発表 -->
          <div class="fade-in">
            <h3 class="text-xl font-black text-neutral-900 mb-4">8．結果発表</h3>
            <p>2027年2月頃、採用者本人に通知するとともに、SNS等で発表します。</p>
            <p class="mt-1 text-neutral-500 text-sm">※発表時期は変更する場合があります。</p>
          </div>

          <!-- 9. 著作権等の取り扱い -->
          <div class="fade-in">
            <h3 class="text-xl font-black text-neutral-900 mb-4">9．著作権等の取り扱い</h3>
            <ul class="list-disc pl-5 space-y-1">
              <li>採用作品の著作権は、採用決定後、雄飛会に譲渡するものとします。</li>
              <li>雄飛会は採用作品をウェブサイト、SNS、印刷物、名刺、広報物、イベント、グッズ等に使用できるものとします。</li>
              <li>ロゴとして使用するために必要な範囲で採用作品の色彩、サイズ、文字配置その他の調整・修正を行う場合があります。</li>
              <li>商標登録等に必要な修正を採用者に依頼する場合があります。</li>
              <li>第三者から権利侵害等の申し立てがあった場合、雄飛会と応募者との間で協議するものとします。</li>
            </ul>
          </div>

          <!-- 10. 生成AIの利用 -->
          <div class="fade-in">
            <h3 class="text-xl font-black text-neutral-900 mb-4">10．生成AIの利用</h3>
            <p>生成AIを利用した作品の応募を認めます。ただし、応募時にその旨を必ず申告してください。申告内容は原則として以下を含むものとします。</p>
            <ul class="list-disc pl-5 space-y-1 mt-3">
              <li>使用した生成AIサービス・ツール名</li>
              <li>生成AIを使用した範囲</li>
            </ul>
            <p class="mt-3 text-neutral-500 text-sm">※生成AIを利用した場合、応募作品が第三者の著作権、商標権その他の権利を侵害していないことを確認した上で応募してください。</p>
            <p class="mt-1 text-neutral-500 text-sm">※提出後に虚偽の申告が判明した場合は、提出を取り消すことがあります。</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 11. 問い合わせ・応募先 -->
    <section id="apply" class="py-24 bg-neutral-50 scroll-mt-20">
      <div class="max-w-4xl mx-auto px-6 lg:px-8">
        <div class="mb-12 fade-in">
          <p class="text-xs font-bold tracking-[0.3em] uppercase text-kaiho-green mb-4">Contact</p>
          <h2 class="text-3xl md:text-5xl font-black tracking-tight mb-6">問い合わせ・応募先</h2>
          <div class="section-divider" style="margin:0"></div>
        </div>

        <div class="bg-white rounded-2xl p-8 shadow-sm fade-in">
          <p class="text-neutral-700 leading-relaxed">下記、雄飛会アドレスまでお申し込みください。</p>
          <p class="mt-3 text-lg font-bold text-neutral-900">alumni@kaihoyuhi.com <span class="text-sm font-normal text-neutral-500">（担当：浦崎）</span></p>
          <div class="mt-8">
            <a
              href="mailto:alumni@kaihoyuhi.com?subject=ロゴデザインコンペ応募"
              class="inline-flex items-center gap-2 bg-kaiho-green text-white font-bold px-6 py-3 rounded-full hover:opacity-90 transition-opacity text-sm"
            >
              メールで応募する <span>&rarr;</span>
            </a>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
useSeoMeta({
  title: 'ロゴデザインコンペ募集要項 | 開邦雄飛会',
  description: '開邦高校同窓会「開邦雄飛会」のシンボルとなるロゴデザインを募集します。応募資格は開邦高校の在校生・卒業生。応募締切は2027年1月4日（月）。',
})

onMounted(() => {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) entry.target.classList.add('visible')
    })
  }, { threshold: 0.15 })
  document.querySelectorAll('.fade-in').forEach(el => observer.observe(el))
})
</script>
