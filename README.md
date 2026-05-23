export default function ProfessionalHRIS() { return ( <div className="min-h-screen bg-slate-100 p-6" dir="rtl"> <div className="max-w-7xl mx-auto space-y-6">

{/* Header */}
    <div className="bg-gradient-to-r from-blue-700 to-cyan-600 rounded-3xl p-8 text-white shadow-xl">
      <h1 className="text-4xl font-extrabold mb-2">
        نظام إدارة الموارد البشرية الاحترافي HRIS
      </h1>
      <p className="text-blue-100 text-lg">
        إدارة الموظفين والحضور والرواتب والإجازات والتقارير في مكان واحد.
      </p>
    </div>

    {/* Stats */}
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-5">
      {[
        {
          title: 'إجمالي الموظفين',
          value: 245,
          color: 'from-blue-500 to-cyan-500',
        },
        {
          title: 'الحضور اليوم',
          value: 210,
          color: 'from-green-500 to-emerald-500',
        },
        {
          title: 'الإجازات',
          value: 18,
          color: 'from-yellow-500 to-orange-500',
        },
        {
          title: 'الغائبون',
          value: 17,
          color: 'from-red-500 to-pink-500',
        },
      ].map((card, i) => (
        <div
          key={i}
          className={`bg-gradient-to-r ${card.color} rounded-3xl p-6 text-white shadow-lg`}
        >
          <h2 className="text-lg opacity-90 mb-3">{card.title}</h2>
          <p className="text-5xl font-bold">{card.value}</p>
        </div>
      ))}
    </div>

    {/* Main Grid */}
    <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">

      {/* Employees Table */}
      <div className="lg:col-span-2 bg-white rounded-3xl shadow-lg overflow-hidden">
        <div className="p-6 border-b border-slate-100 flex items-center justify-between">
          <div>
            <h2 className="text-2xl font-bold text-slate-800">
              سجل الموظفين
            </h2>
            <p className="text-slate-500 mt-1">
              إدارة بيانات الموظفين الحالية
            </p>
          </div>

          <button className="bg-blue-600 hover:bg-blue-700 text-white px-5 py-3 rounded-2xl font-semibold transition">
            + إضافة موظف
          </button>
        </div>

        <div className="overflow-x-auto">
          <table className="w-full text-right">
            <thead className="bg-slate-50 text-slate-600">
              <tr>
                <th className="p-5">الرقم</th>
                <th className="p-5">الاسم</th>
                <th className="p-5">القسم</th>
                <th className="p-5">الوظيفة</th>
                <th className="p-5">الراتب</th>
                <th className="p-5">الحالة</th>
              </tr>
            </thead>

            <tbody className="divide-y divide-slate-100">
              {[
                {
                  id: 1,
                  name: 'أحمد محمد',
                  dep: 'المحاسبة',
                  job: 'محاسب',
                  salary: '1200$',
                  status: 'حاضر',
                },
                {
                  id: 2,
                  name: 'سارة علي',
                  dep: 'الموارد البشرية',
                  job: 'مسؤولة توظيف',
                  salary: '1500$',
                  status: 'إجازة',
                },
                {
                  id: 3,
                  name: 'محمد حسن',
                  dep: 'تقنية المعلومات',
                  job: 'مطور ويب',
                  salary: '2000$',
                  status: 'حاضر',
                },
                {
                  id: 4,
                  name: 'ليلى خالد',
                  dep: 'التسويق',
                  job: 'مديرة تسويق',
                  salary: '1700$',
                  status: 'غائب',
                },
              ].map((emp) => (
                <tr key={emp.id} className="hover:bg-slate-50 transition">
                  <td className="p-5 font-medium">#{emp.id}</td>
                  <td className="p-5 font-bold text-slate-800">{emp.name}</td>
                  <td className="p-5 text-slate-600">{emp.dep}</td>
                  <td className="p-5 text-slate-600">{emp.job}</td>
                  <td className="p-5 text-slate-700 font-semibold">{emp.salary}</td>
                  <td className="p-5">
                    <span
                      className={`px-4 py-2 rounded-full text-xs font-bold ${
                        emp.status === 'حاضر'
                          ? 'bg-green-100 text-green-700'
                          : emp.status === 'إجازة'
                          ? 'bg-yellow-100 text-yellow-700'
                          : 'bg-red-100 text-red-700'
                      }`}
                    >
                      {emp.status}
                    </span>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </div>

      {/* Side Panels */}
      <div className="space-y-6">

        {/* Attendance */}
        <div className="bg-white rounded-3xl shadow-lg p-6">
          <h2 className="text-2xl font-bold text-slate-800 mb-5">
            الحضور اليومي
          </h2>

          <div className="space-y-4">
            {[
              {
                name: 'أحمد محمد',
                time: '08:00 AM',
              },
              {
                name: 'محمد حسن',
                time: '08:15 AM',
              },
              {
                name: 'سارة علي',
                time: 'إجازة',
              },
            ].map((item, i) => (
              <div
                key={i}
                className="flex items-center justify-between bg-slate-50 rounded-2xl p-4"
              >
                <div>
                  <h3 className="font-bold text-slate-800">
                    {item.name}
                  </h3>
                </div>

                <span className="text-sm text-slate-500">
                  {item.time}
                </span>
              </div>
            ))}
          </div>
        </div>

        {/* Payroll */}
        <div className="bg-white rounded-3xl shadow-lg p-6">
          <h2 className="text-2xl font-bold text-slate-800 mb-5">
            الرواتب
          </h2>

          <div className="space-y-5">
            <div>
              <div className="flex justify-between mb-2">
                <span className="text-slate-600">إجمالي الرواتب</span>
                <span className="font-bold">45,000$</span>
              </div>

              <div className="w-full bg-slate-100 rounded-full h-3">
                <div className="bg-blue-600 h-3 rounded-full w-[80%]"></div>
              </div>
            </div>

            <div>
              <div className="flex justify-between mb-2">
                <span className="text-slate-600">المكافآت</span>
                <span className="font-bold">8,000$</span>
              </div>

              <div className="w-full bg-slate-100 rounded-full h-3">
                <div className="bg-green-500 h-3 rounded-full w-[55%]"></div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    {/* Leave Requests */}
    <div className="bg-white rounded-3xl shadow-lg p-6">
      <div className="flex items-center justify-between mb-6">
        <div>
          <h2 className="text-2xl font-bold text-slate-800">
            طلبات الإجازات
          </h2>
          <p className="text-slate-500 mt-1">
            مراجعة طلبات الإجازة والموافقة عليها
          </p>
        </div>

        <button className="bg-emerald-600 hover:bg-emerald-700 text-white px-5 py-3 rounded-2xl font-semibold transition">
          مراجعة الطلبات
        </button>
      </div>

      <div className="overflow-x-auto">
        <table className="w-full text-right">
          <thead className="bg-slate-50 text-slate-600">
            <tr>
              <th className="p-4">الموظف</th>
              <th className="p-4">نوع الإجازة</th>
              <th className="p-4">من</th>
              <th className="p-4">إلى</th>
              <th className="p-4">الحالة</th>
            </tr>
          </thead>

          <tbody className="divide-y divide-slate-100">
            {[
              {
                employee: 'سارة علي',
                type: 'سنوية',
                from: '2026-05-20',
                to: '2026-05-25',
                status: 'مقبولة',
              },
              {
                employee: 'ليلى خالد',
                type: 'مرضية',
                from: '2026-05-22',
                to: '2026-05-24',
                status: 'قيد المراجعة',
              },
            ].map((leave, i) => (
              <tr key={i} className="hover:bg-slate-50">
                <td className="p-4 font-semibold">{leave.employee}</td>
                <td className="p-4">{leave.type}</td>
                <td className="p-4">{leave.from}</td>
                <td className="p-4">{leave.to}</td>
                <td className="p-4">
                  <span
                    className={`px-4 py-2 rounded-full text-xs font-bold ${
                      leave.status === 'مقبولة'
                        ? 'bg-green-100 text-green-700'
                        : 'bg-yellow-100 text-yellow-700'
                    }`}
                  >
                    {leave.status}
                  </span>
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  </div>
</div>

); }
