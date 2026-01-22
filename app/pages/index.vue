<template>
  <DefaultLayout>
    <section class="grid-section">
      <h1 class="page-title">Information Technology</h1>
      <div class="card-grid">
        <div class="info-card" v-for="(card, index) in cards" :key="index">
          <div class="icon">🟢</div>
          <h2>{{ card.title }}</h2>
          <p>{{ card.description }}</p>
        </div>
      </div>
    </section>
     <div class="objective-page">
    <h1 class="page-title">วัตถุประสงค์</h1>

    <div class="objective-grid">
      <div v-for="(item, index) in objectives" :key="index" class="objective-card">
        <img :src="item.image" alt="หัวข้อ" class="objective-icon" />
        <p class="objective-text">{{ item.text }}</p>
      </div>
    </div>
  </div>
  </DefaultLayout>
</template>

<script setup>

const cards = [
  { title: 'Web Development', description: 'สอนทำเว็บไซต์แบบครบวงจร ตั้งแต่พื้นฐานจนถึงขั้นใช้งานจริง ครอบคลุม HTML, CSS, JavaScript, Frameworks พร้อมเทคนิคที่ใช้ในงานจริง' },
  { title: 'Programming & Software', description: 'พัฒนาโปรแกรมตั้งแต่เริ่มต้นถึงระดับมืออาชีพ เรียนรู้ภาษา Python, Java, C# พร้อมทำโปรเจกต์และระบบที่ใช้งานจริงในองค์กร' },
  { title: 'Network & Infrastructure', description: 'เรียนรู้โครงสร้างระบบเครือข่าย ตั้งแต่การตั้งค่าอุปกรณ์ ไปจนถึงระบบเซิร์ฟเวอร์ และการดูแลความปลอดภัย' },
  { title: 'Graphic & UI/UX Design', description: 'ฝึกสกิลการออกแบบครบวงจรสำหรับงานดิจิทัล ครอบคลุมโลโก้ อินโฟกราฟิก และ UI/UX เพื่อใช้งานกับเว็บและแอปอย่างมืออาชีพ' }
];

const objectives = [
  {
    image: '/Images/h1.jpg',
    text: 'เพื่อให้สามารถประยุกต์ใช้ความรู้และทักษะด้านภาษาและการสื่อสาร ทักษะการคิดและการแก้ปัญหา และทักษะทางสังคมและการดำรงชีวิตในการพัฒนาตนเองและวิชาชีพ'
  },
  {
    image: '/Images/h2.jpg',
    text: 'เพื่อให้มีความเข้าใจและสามารถประยุกต์ใช้หลักการบริหารและจัดการวิชาชีพ การใช้เทคโนโลยีสารสนเทศและหลักการงานอาชีพที่สัมพันธ์เกี่ยวข้องกับการพัฒนาวิชาชีพเทคโนโลยีสารสนเทศให้ทันต่อการเปลี่ยนแปลงและความก้าวหน้าของเศรษฐกิจ สังคมและเทคโนโลยี'
  },
  {
    image: '/Images/h3.jpg',
    text: 'เพื่อให้มีความเข้าใจในหลักการและกระบวนการทํางานในกลุ่มงานพื้นฐานด้านเทคโนโลยีสารสนเทศ'
  },
  {
    image: '/Images/h4.jpg',
    text: 'เพื่อให้สามารถประยุกต์ใช้ความรู้และเทคโนโลยีด้านเทคโนโลยีสารสนเทศในการพัฒนาตนเองและวิชาชีพ'
  },
  {
    image: '/Images/h5.jpg',
    text: 'เพื่อให้สามารถปฏิบัติงานวิเคราะห์ แก้ปัญหา สร้างสรรค์และนำเทคโนโลยีมาใช้ในการพัฒนาซอฟต์แวร์คอมพิวเตอร์ พัฒนาระบบเครือข่ายคอมพิวเตอร์ พัฒนาระบบสมองกลฝังตัวและไอทีพัฒนาคอมพิวเตอร์กราฟิก เกมส์ และอนิเมชั่น'
  },
  {
    image: '/Images/h6.jpg',
    text: 'เพื่อสามารถปฏิบัติงานในอาชีพนักพัฒนาซอฟต์แวร์คอมพิวเตอร์ หรือนักพัฒนาระบบเครือข่ายคอมพิวเตอร์และความปลอดภัย หรือนักพัฒนาระบบสมองกลฝังตัวและไอโอที หรือนักพัฒนาคอมพิวเตอร์กราฟิกเกมส์และอนิเมชั่น ในสถานประกอบการและประกอบอาชีพอิสระ รวมทั้งการใช้ความรู้และทักษะเป็นพื้นฐานในการศึกษาต่อในระดับขึ้นได้'
  },
  {
    image: '/Images/h7.jpg',
    text: 'เพื่อให้มีเจตคติที่ดีต่องานอาชีพ มีความคิดริ เริ่มสร้างสรรค์ ซื่อสัตย์สุจริต มีระเบียบวินัย มีความรับผิดชอบต่อสังคม สิ่งแวดล้อม ต่อต้านความรุนแรงและสารเสพติด'
  }
]
   
 

</script>

 
<style scoped>
.grid-section {
  padding: 2rem;
  text-align: center;
  color: white;
}
.page-title {
  font-size: 2rem;
  margin-bottom: 2rem;
}
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}
.info-card {
  background-color: #222;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 0 10px rgba(0,0,0,0.3);
  transition: transform 0.2s ease;
}
.info-card:hover {
  transform: translateY(-5px);
}
.icon {
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
}
h2 {
  font-size: 1.2rem;
  margin-bottom: 0.5rem;
}
p {
  font-size: 0.95rem;
  line-height: 1.5;
}

.objective-page {
  padding: 2rem;
  background-color: #111;
  color: white;
}

.page-title {
  font-size: 2rem;
  color: #7d3bf6;
  margin-bottom: 2rem;
  text-align: center;
}

.objective-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
}

.objective-card {
  background-color: #222;
  padding: 2rem;
  border-radius: 1rem;
  text-align: center;
  box-shadow: 0 0 10px rgba(0,0,0,0.5);
  transition: transform 0.2s ease;
}

.objective-card:hover {
  transform: translateY(-5px);
}

.objective-img {
  width: 120px;
  height: 120px;
  object-fit: contain;
  margin-bottom: 1rem;
}

.objective-text {
  font-size: 1rem;
  line-height: 1.8;
  color: #ddd;
}
</style>
