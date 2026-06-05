# HomeMade Pickles & Snacks - Taste the Best

> "Preserving Traditions, One Jar at a Time."

A cloud-based culinary platform revolutionizing access to authentic, handcrafted pickles and snacks. This initiative combines artisanal craftsmanship with modern technology to deliver farm-fresh, preservative-free flavors directly to consumers.

### **Tech Stack**
- **Backend**: Flask (Python)
- **Hosting**: AWS EC2 for scalable performance
- **Database**: DynamoDB for real-time inventory tracking
- **Frontend**: HTML, CSS, JavaScript

### **Key Features**
1. **Scalable Order Management**: Handles traffic spikes during promotional events. Backend processes hundreds of concurrent orders, updates inventory in real-time, and manages user sessions without performance degradation.
2. **Real-Time Inventory Tracking**: Instant stock deduction on purchase. Staff dashboards monitor availability and fulfillment progress to minimize overselling risks and ensure timely restocking.
3. **Subscription Management**: Seamless browsing, ordering, and recurring delivery options.
4. **Sustainability Focus**: Partnerships with local farmers and eco-friendly packaging.

### **Scenarios Handled**
**Scenario 1: High Demand Processing**  
During promotional events, the cloud infrastructure scales to process simultaneous orders from hundreds of users. Requests are handled efficiently with real-time inventory updates and minimal wait times.

**Scenario 2: Live Inventory Updates**  
When a customer places an order, stock levels auto-update and transaction details are recorded. Staff receive updated dashboards to monitor fulfillment and trigger restocking.

### **Setup Locally**
```bash
git clone https://github.com/Tejasri47/Home-Made-Pickles.git
cd Home-Made-Pickles
pip install -r requirements.txt
python app.py
