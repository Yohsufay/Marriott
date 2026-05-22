<!DOCTYPE html>  
<html lang="zh-CN">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>**万豪度假会积分攻略**</title>  
    <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>  
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>  
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>  
</head>  
<body style="margin:0;padding:0;">  
<div id="root"></div>  
  
<script type="text/babel">  
const { useState } = React;  
  
const categoryData = **[**  
  {  
    id: "hotel",  
    icon: "🏨",  
    title: "**酒店住宿兑换**",  
    subtitle: "**度假会积分兑换全球度假酒店**",  
    color: "#C9A84C",  
    bannerImg: "https://images.unsplash.com/photo-1566073771259-6a8506099945?w=900&q=80",  
    list: **[**  
      {  
        name: "**经济实惠型酒店**",  
        desc: "**万枫、万怡、福朋等商务度假酒店**",  
        clubPoints: "125 - 375 **积分**/**晚**",  
        bonvoyPoints: "5000 - 15000 **旅享家积分**",  
        cashPrice: "**参考市价** ¥400 - 1200/**晚**",  
        tip: "**日常出行、会员保级首选**",  
        color: "#8aab6e",  
        img: "https://images.unsplash.com/photo-1631049307264-da0ec9d70304?w=600&q=80"  
      },  
      {  
        name: "**中高端经典酒店**",  
        desc: "**喜来登、万丽、威斯汀星级酒店**",  
        clubPoints: "375 - 750 **积分**/**晚**",  
        bonvoyPoints: "15000 - 30000 **旅享家积分**",  
        cashPrice: "**参考市价** ¥1000 - 3000/**晚**",  
        tip: "**家庭度假性价比最高区间**",  
        color: "#C9A84C",  
        img: "https://images.unsplash.com/photo-1551882547-ff40c63fe5fa?w=600&q=80"  
      },  
      {  
        name: "**高端奢华酒店**",  
        desc: "W**酒店、**JW**万豪、瑞吉度假酒店**",  
        clubPoints: "750 - 2000 **积分**/**晚**",  
        bonvoyPoints: "30000 - 80000 **旅享家积分**",  
        cashPrice: "**参考市价** ¥2000 - 12000/**晚**",  
        tip: "**三亚、东南亚网红度假优选**",  
        color: "#7EB8C9",  
        img: "https://images.unsplash.com/photo-1520250497591-112f2f40a3f4?w=600&q=80"  
      },  
      {  
        name: "**顶奢海岛度假酒店**",  
        desc: "**马尔代夫丽思卡尔顿顶级房型**",  
        clubPoints: "2500 - 3750+ **积分**/**晚**",  
        bonvoyPoints: "100000 - 150000+ **旅享家积分**",  
        cashPrice: "**参考市价** ¥20000 - 35000/**晚**",  
        tip: "**蜜月、高端旅居极致体验**",  
        color: "#E8916A",  
        img: "https://images.unsplash.com/photo-1540541338537-dc4b4b557f93?w=600&q=80"  
      }  
    **]**,  
    tips: **[**  
      { icon: "💡", text: "**住**5**付**4**福利：预订**5**晚仅扣除**4**晚积分，高端住宿大幅省钱**" },  
      { icon: "📝", text: "2026**新规：房券可额外增补最高**25000**旅享家积分升级房型**" },  
      { icon: "🔄", text: "**兑换路径：度假会积分**→Abound**交换计划**→**旅享家积分预订**" }  
    **]**  
  },  
  {  
    id: "cruise",  
    icon: "🚢",  
    title: "**游轮旅行兑换**",  
    subtitle: "**积分兑换豪华游轮出海旅程**",  
    color: "#7EB8C9",  
    bannerImg: "https://images.unsplash.com/photo-1548574505-5e239809ee19?w=900&q=80",  
    list: **[**  
      {  
        name: "**常规远洋游轮航线**",  
        desc: "**皇家加勒比、诺唯真、公主邮轮**7**晚航程**",  
        clubPoints: "1250 - 7500 **积分**/**航次**",  
        bonvoyPoints: "50000 - 300000 **旅享家积分**",  
        cashPrice: "**覆盖阿拉斯加、加勒比热门航线**",  
        tip: "**会员赠送**75-150**美元岸上观光消费金**",  
        color: "#5CB87A",  
        img: "https://images.unsplash.com/photo-1548574505-5e239809ee19?w=600&q=80"  
      },  
      {  
        name: "**游轮专属特价船票**",  
        desc: "Cruise Escapes**限定超值出海套餐**",  
        clubPoints: "500 - 3000 **积分直接兑换**",  
        bonvoyPoints: "20000 - 120000 **旅享家积分**",  
        cashPrice: "**墨西哥、加勒比短途度假航线**",  
        tip: "**积分直接抵扣，无额外附加费用**",  
        color: "#C9A84C",  
        img: "https://images.unsplash.com/photo-1571663435506-e177e2468667?w=600&q=80"  
      },  
      {  
        name: "**丽思卡尔顿奢华游艇**",  
        desc: "**地中海、北欧顶级私人游艇航程**",  
        clubPoints: "4500**积分抵扣**1000**美元**",  
        bonvoyPoints: "180000**旅享家积分抵扣**",  
        cashPrice: "**高端私人定制海上度假**",  
        tip: "2250**积分可追加抵扣**500**美元船费**",  
        color: "#A67FC4",  
        img: "https://images.unsplash.com/photo-1599779355434-3d4b26cbfc30?w=600&q=80"  
      }  
    **]**,  
    tips: **[**  
      { icon: "👑", text: "**会员等级福利：普通会员**75**美金观光金，顶级会员可达**150**美金**" },  
      { icon: "🌊", text: "**积分可直接兑换船票，也可抵扣航程内消费项目**" }  
    **]**  
  },  
  {  
    id: "experience",  
    icon: "🎪",  
    title: "**高端特色体验**",  
    subtitle: "Moments**平台稀缺趣味体验兑换**",  
    color: "#A67FC4",  
    bannerImg: "https://images.unsplash.com/photo-1600565193348-f74bd3c7ccdf?w=900&q=80",  
    list: **[**  
      {  
        name: "**日常休闲体验**",  
        desc: "**城市私导、厨艺课程、文化研学小团**",  
        clubPoints: "500 - 1250 **积分**/**次**",  
        bonvoyPoints: "20000 - 50000 **旅享家积分**",  
        cashPrice: "**小众沉浸式休闲体验项目**",  
        tip: "**适合家庭、朋友结伴参与**",  
        color: "#5CB87A",  
        img: "https://images.unsplash.com/photo-1556911220-bda9f7f7597e?w=600&q=80"  
      },  
      {  
        name: "**体育赛事**VIP**体验**",  
        desc: "F1**围场、网球大师赛、球赛包厢席位**",  
        clubPoints: "1250 - 12500 **积分**/**次**",  
        bonvoyPoints: "50000 - 500000 **旅享家积分**",  
        cashPrice: "**近距离接触体育明星互动**",  
        tip: "**热门场次采用积分竞拍模式兑换**",  
        color: "#E8916A",  
        img: "https://images.unsplash.com/photo-1541773367-0f5f3c9b9f9?w=600&q=80"  
      },  
      {  
        name: "**娱乐明星专属体验**",  
        desc: "**演唱会后台、明星见面会、私享晚宴**",  
        clubPoints: "2000 - 10000 **积分**/**次**",  
        bonvoyPoints: "80000 - 400000 **旅享家积分**",  
        cashPrice: "**市面稀缺无法购买的专属权益**",  
        tip: "**名额有限，兑换后锁定使用档期**",  
        color: "#A67FC4",  
        img: "https://images.unsplash.com/photo-1516450360452-9312f5e86fc7?w=600&q=80"  
      }  
    **]**,  
    tips: **[**  
      { icon: "🔨", text: "**热门体验竞拍无积分上限，根据热度合理消耗积分**" },  
      { icon: "✨", text: "**所有体验需转换旅享家积分后，在**Moments**官方平台兑换**" }  
    **]**  
  },  
  {  
    id: "dining",  
    icon: "🍽️",  
    title: "**酒店餐饮兑换**",  
    subtitle: "**积分抵扣餐食、下午茶、高端宴席**",  
    color: "#E8916A",  
    bannerImg: "https://images.unsplash.com/photo-1414235077428-338989a2e8c0?w=900&q=80",  
    list: **[**  
      {  
        name: "**轻食饮品兑换**",  
        desc: "**咖啡、冰淇淋、甜品小食**",  
        clubPoints: "15 **积分**/**份**",  
        bonvoyPoints: "600 **旅享家积分**",  
        cashPrice: "**酒店大堂休闲简食**",  
        tip: "**随手消耗小额积分首选**",  
        color: "#5CB87A",  
        img: "https://images.unsplash.com/photo-1509042239860-f550ce714b67?w=600&q=80"  
      },  
      {  
        name: "**下午茶简餐套餐**",  
        desc: "**酒店招牌下午茶、西式简餐**",  
        clubPoints: "25 **积分**/**份**",  
        bonvoyPoints: "1000 **旅享家积分**",  
        cashPrice: "**人均百元级休闲餐食**",  
        tip: "**三亚艾迪逊等酒店均可使用**",  
        color: "#C9A84C",  
        img: "https://images.unsplash.com/photo-1551024506-0bccd828d307?w=600&q=80"  
      },  
      {  
        name: "**正餐酒水套餐**",  
        desc: "**中西正餐、进口精选葡萄酒**",  
        clubPoints: "40 **积分**/**份**",  
        bonvoyPoints: "1600 **旅享家积分**",  
        cashPrice: "**酒店正餐宴席标准**",  
        tip: "**入住期间均可抵扣账单**",  
        color: "#7EB8C9",  
        img: "https://images.unsplash.com/photo-1476224203421-9ac39bcb3327?w=600&q=80"  
      },  
      {  
        name: "**米其林私厨晚宴**",  
        desc: "**星级主厨定制高端聚餐宴席**",  
        clubPoints: "500 - 2500 **积分**/**位**",  
        bonvoyPoints: "20000 - 100000 **旅享家积分**",  
        cashPrice: "**高端圈层私享餐饮体验**",  
        tip: "**稀缺宴席名额，提前预约兑换**",  
        color: "#E8916A",  
        img: "https://images.unsplash.com/photo-1600565193348-f74bd3c7ccdf?w=600&q=80"  
      }  
    **]**,  
    tips: **[**  
      { icon: "⚠️", text: "**外包餐饮门店不支持积分抵扣，仅直营餐厅可用**" },  
      { icon: "💰", text: "**非住店消费每**1**美元可累积**5**基础旅享家积分**" },  
      { icon: "🏆", text: "**高阶会员享餐厅**10%-20%**专属消费折扣**" }  
    **]**  
  },  
  {  
    id: "spa",  
    icon: "💆‍♀️",  
    title: "SPA**水疗兑换**",  
    subtitle: "**积分兑换酒店养生理疗服务**",  
    color: "#A67FC4",  
    bannerImg: "https://images.unsplash.com/photo-1544161515-4ab6ce6db874?w=900&q=80",  
    list: **[**  
      {  
        name: "**基础舒缓理疗**",  
        desc: "**全身按摩、足部护理、基础护肤**",  
        clubPoints: "200 - 500 **积分**/**次**",  
        bonvoyPoints: "8000 - 20000 **旅享家积分**",  
        cashPrice: "**常规酒店养生护理项目**",  
        tip: "**度假放松身心基础选择**",  
        color: "#5CB87A",  
        img: "https://images.unsplash.com/photo-1519823550768-ea39c9ddcb22?w=600&q=80"  
      },  
      {  
        name: "**高端定制**SPA**套餐**",  
        desc: "**瑞吉铱瑞、**W**酒店特色奢华理疗**",  
        clubPoints: "500 - 1250 **积分**/**次**",  
        bonvoyPoints: "20000 - 50000 **旅享家积分**",  
        cashPrice: "**顶配康养护肤全套服务**",  
        tip: "**高端度假村专属特色项目**",  
        color: "#E8916A",  
        img: "https://images.unsplash.com/photo-1507652332229-4286586a7068?w=600&q=80"  
      }  
    **]**,  
    tips: **[**  
      { icon: "📋", text: "**通用方式：消费计入房账，退房统一使用积分抵扣结算**" },  
      { icon: "📞", text: "**部分门店支持前台直接积分付款，建议提前电话确认规则**" }  
    **]**  
  },  
  {  
    id: "airline",  
    icon: "✈️",  
    title: "**航空里程转换**",  
    subtitle: "**积分兑换机票里程，出行性价比巅峰**",  
    color: "#5CB87A",  
    bannerImg: "https://images.unsplash.com/photo-1436491865332-7a61a109cc05?w=900&q=80",  
    list: **[**  
      {  
        name: "**通用航司里程兑换**",  
        desc: "**美联航、全日空、国泰、南航等**40**余家航司**",  
        clubPoints: "1500**积分兑换档位**",  
        bonvoyPoints: "60000**旅享家积分基础兑换**",  
        cashPrice: "**兑换国内外往返机票、升舱权益**",  
        tip: "3**旅享家积分**=1**航空里程，大额兑换赠额外里程**",  
        color: "#7EB8C9",  
        img: "https://images.unsplash.com/photo-1436491865332-7a61a109cc05"  
      },  
      {  
        name: "**业主专属里程通道**",  
        desc: "**度假会会员直兑里程，无需中转旅享家**",  
        clubPoints: "500**积分起兑，**250**积分追加**",  
        bonvoyPoints: "**无中间转换，直接获取里程**",  
        cashPrice: "**年度累计最高兑换**40000**航空里程**",  
        tip: "**起兑即可获得**8000**基础航空里程**",  
        color: "#C9A84C",  
        img: "https://images.unsplash.com/photo-1569025690938-a00729c9e1f9?w=600&q=80"  
      }  
    **]**,  
    tips: **[**  
      { icon: "🎁", text: "**单次**60000**旅享家积分兑换，额外赠送**5000**里程奖励**" },  
      { icon: "⏱️", text: "**里程到账时效不一，最快即时到账，最长约**6**周**" },  
      { icon: "💎", text: "**美联航兑换比例最优，是积分价值最高用法**" }  
    **]**  
  }  
**]**;  
  
function GoodsCard({ item }) {  
  return (  
    <div style={{  
      background: "#13100a",  
      border: `1px solid ${item.color}33`,  
      borderRadius: "12px",  
      overflow: "hidden",  
      marginBottom: "14px"  
    }}>  
      <div style={{ display: "flex", height: "95px" }}>  
        <img  
          src={item.img}  
          alt={item.name}  
          style={{ width: "135px", objectFit: "cover", flexShrink: 0 }}  
        />  
        <div style={{ padding: "12px 14px", flex: 1 }}>  
          <div style={{ fontSize: "14px", color: "#f0e0c0", fontWeight: 500, marginBottom: "4px" }}>  
            {item.name}  
          </div>  
          <div style={{ fontSize: "11px", color: "#aaa", lineHeight: 1.4, marginBottom: "4px" }}>  
            {item.desc}  
          </div>  
          <div style={{ fontSize: "11px", color: "#8a7a62" }}>{item.cashPrice}</div>  
        </div>  
      </div>  
      <div style={{  
        background: item.color + "11",  
        borderTop: `1px solid ${item.color}22`,  
        padding: "12px 14px"  
      }}>  
        <div style={{ marginBottom: "6px" }}>  
          <span style={{ fontSize: "13px", color: item.color, fontWeight: "bold" }}>  
            **度假会积分：**{item.clubPoints}  
          </span>  
        </div>  
        <div style={{ fontSize: "11px", color: "#999", marginBottom: "4px" }}>  
          **对应旅享家积分：**{item.bonvoyPoints}  
        </div>  
        <div style={{ fontSize: "11px", color: "#a08060" }}>💡 {item.tip}</div>  
      </div>  
    </div>  
  );  
}  
  
function TipItem({ tip }) {  
  return (  
    <div style={{  
      display: "flex",  
      gap: "10px",  
      alignItems: "flex-start",  
      marginBottom: "10px",  
      background: "#13100a",  
      border: "1px solid #2a1f0d",  
      borderRadius: "8px",  
      padding: "11px 14px"  
    }}>  
      <span style={{ fontSize: "16px", flexShrink: 0 }}>{tip.icon}</span>  
      <span style={{ fontSize: "13px", color: "#a08060", lineHeight: 1.6 }}>{tip.text}</span>  
    </div>  
  );  
}  
  
function MarriottClubGuide() {  
  const **[**activeTab, setActiveTab**]** = useState("hotel");  
  const currentInfo = categoryData.find(item => item.id === activeTab);  
  
  return (  
    <div style={{  
      fontFamily: "Arial, sans-serif",  
      background: "#0a0806",  
      minHeight: "100vh",  
      color: "#f0e6d0"  
    }}>  
      <div style={{  
        background: "linear-gradient(180deg, #1a1208 0%, #0a0806 100%)",  
        borderBottom: "1px solid #3d2d14",  
        padding: "30px 20px 20px",  
        textAlign: "center",  
        position: "relative"  
      }}>  
        <div style={{  
          position: "absolute", inset: 0,  
          backgroundImage: "radial-gradient(ellipse at 50% 0%, rgba(201,168,76,0.12) 0%, transparent 70%)",  
          pointerEvents: "none"  
        }} />  
        <div style={{  
          fontSize: "10px",  
          letterSpacing: "4px",  
          color: "#C9A84C",  
          marginBottom: "8px"  
        }}>MARRIOTT VACATION CLUB</div>  
        <h1 style={{ fontSize: "26px", margin: "0 0 6px", fontWeight: "normal" }}>  
          **万豪度假会积分全攻略**  
        </h1>  
        <p style={{ fontSize: "12px", color: "#8a7a62", margin: 0 }}>  
          **度假会积分专属兑换明细** **·** 2026**最新规则**  
        </p>  
      </div>  
  
      <div style={{  
        display: "flex",  
        overflowX: "auto",  
        gap: "8px",  
        padding: "15px",  
        background: "#0d0a06",  
        borderBottom: "1px solid #1e1508",  
        scrollbarWidth: "none"  
      }}>  
        {categoryData.map(tab => (  
          <button  
            key={tab.id}  
            onClick={() => setActiveTab(tab.id)}  
            style={{  
              flexShrink: 0,  
              padding: "8px 14px",  
              borderRadius: "99px",  
              border: activeTab === tab.id ? `1px solid ${tab.color}` : "1px solid #2a1f0d",  
              background: activeTab === tab.id ? `${tab.color}22` : "transparent",  
              color: activeTab === tab.id ? tab.color : "#6a5a44",  
              fontSize: "12px",  
              cursor: "pointer",  
              whiteSpace: "nowrap",  
              transition: "all 0.2s ease"  
            }}  
          >  
            {tab.icon} {tab.title}  
          </button>  
        ))}  
      </div>  
  
      <div style={{ position: "relative", height: "170px" }}>  
        <img  
          src={currentInfo.bannerImg}  
          alt={currentInfo.title}  
          style={{ width: "100%", height: "100%", objectFit: "cover" }}  
        />  
        <div style={{  
          position: "absolute", inset: 0,  
          background: "linear-gradient(to top, #0a0806 0%, rgba(10,8,6,0.2) 70%, transparent 100%)"  
        }} />  
        <div style={{ position: "absolute", bottom: "15px", left: "20px" }}>  
          <div style={{ fontSize: "24px", marginBottom: "2px" }}>{currentInfo.icon}</div>  
          <h2 style={{ margin: 0, fontSize: "20px", color: currentInfo.color, fontWeight: "normal" }}>  
            {currentInfo.title}  
          </h2>  
          <p style={{ margin: 0, fontSize: "12px", color: "#aaa" }}>{currentInfo.subtitle}</p>  
        </div>  
      </div>  
  
      <div style={{ padding: "16px", maxWidth: "720px", margin: "0 auto" }}>  
        {currentInfo.list.map((item, idx) => (  
          <GoodsCard key={idx} item={item} />  
        ))}  
  
        <div style={{  
          borderTop: "1px solid #2a1f0d",  
          paddingTop: "16px",  
          marginTop: "10px"  
        }}>  
          <div style={{ fontSize: "14px", color: currentInfo.color, marginBottom: "12px" }}>  
            📌 **兑换须知**  
          </div>  
          {currentInfo.tips.map((tip, idx) => (  
            <TipItem key={idx} tip={tip} />  
          ))}  
        </div>  
  
        <div style={{ textAlign: "center", padding: "25px 0 30px", fontSize: "10px", color: "#665540" }}>  
          **积分数值为参考区间，实际兑换以官方实时数据为准**  
        </div>  
      </div>  
    </div>  
  );  
}  
  
ReactDOM.createRoot(document.getElementById('root')).render(<MarriottClubGuide />);  
</script>  
</body>  
</html>  
