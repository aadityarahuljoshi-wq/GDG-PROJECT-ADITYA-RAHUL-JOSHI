# GDG-PROJECT-ADITYA-RAHUL-JOSHI
import React, { useState } from 'react';
import { Layout } from './components/Layout';
import { Dashboard } from './components/Dashboard';
import { SubscriptionList } from './components/SubscriptionList';
import { Analytics } from './components/Analytics';
import { SharingHub } from './components/SharingHub';
import { AddSubscriptionModal } from './components/AddSubscriptionModal';
import { INITIAL_SUBSCRIPTIONS } from './constants';
import { Subscription } from './types';

function App() {
  const [activeTab, setActiveTab] = useState('dashboard');
  const [subscriptions, setSubscriptions] = useState<Subscription[]>(INITIAL_SUBSCRIPTIONS);
  const [isModalOpen, setIsModalOpen] = useState(false);

  const handleAddSubscription = (newSub: Subscription) => {
    setSubscriptions(prev => [newSub, ...prev]);
  };

  const handleDeleteSubscription = (id: string) => {
    setSubscriptions(prev => prev.filter(s => s.id !== id));
  };

  const renderContent = () => {
    switch (activeTab) {
      case 'dashboard':
        return <Dashboard subscriptions={subscriptions} />;
      case 'subscriptions':
        return <SubscriptionList subscriptions={subscriptions} onDelete={handleDeleteSubscription} />;
      case 'analytics':
        return <Analytics subscriptions={subscriptions} />;
      case 'sharing':
        return <SharingHub subscriptions={subscriptions} />;
      default:
        return <Dashboard subscriptions={subscriptions} />;
    }
  };

  return (
    <>
      <Layout 
        activeTab={activeTab} 
        setActiveTab={setActiveTab}
        onAddClick={() => setIsModalOpen(true)}
      >
        {renderContent()}
      </Layout>
      
      <AddSubscriptionModal 
        isOpen={isModalOpen}
        onClose={() => setIsModalOpen(false)}
        onAdd={handleAddSubscription}
      />
    </>
  );
}


export default App;

import React, { useState } from 'react';
import { BillingCycle, Category, Subscription } from '../types';
import { parseSubscriptionFromText } from '../services/geminiService';
import { X, Wand2, Loader2, Check } from 'lucide-react';

interface AddSubscriptionModalProps {
  isOpen: boolean;
  onClose: () => void;
  onAdd: (sub: Subscription) => void;
}

export const AddSubscriptionModal: React.FC<AddSubscriptionModalProps> = ({ isOpen, onClose, onAdd }) => {
  const [activeTab, setActiveTab] = useState<'manual' | 'ai'>('manual');
  const [loading, setLoading] = useState(false);
  
  // AI State
  const [aiInput, setAiInput] = useState('');
  
  // Manual State
  const [formData, setFormData] = useState<Partial<Subscription>>({
    name: '',
    cost: 0,
    currency: 'USD',
    billingCycle: BillingCycle.MONTHLY,
    category: Category.OTHER,
    nextRenewalDate: new Date().toISOString().split('T')[0],
    autoPayEnabled: true
  });

  if (!isOpen) return null;

  const handleAiParse = async () => {
    if (!aiInput.trim()) return;
    setLoading(true);
    const result = await parseSubscriptionFromText(aiInput);
    if (result) {
      setFormData(prev => ({ ...prev, ...result }));
      setActiveTab('manual'); // Switch to manual for review
    }
    setLoading(false);
  };

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (!formData.name || !formData.cost) return;

    const newSub: Subscription = {
      id: Math.random().toString(36).substr(2, 9),
      name: formData.name!,
      cost: Number(formData.cost),
      currency: formData.currency || 'USD',
      billingCycle: (formData.billingCycle as BillingCycle) || BillingCycle.MONTHLY,
      category: (formData.category as Category) || Category.OTHER,
      nextRenewalDate: formData.nextRenewalDate || new Date().toISOString(),
      autoPayEnabled: formData.autoPayEnabled || false
    };

    onAdd(newSub);
    onClose();
    // Reset form
    setFormData({
        name: '',
        cost: 0,
        currency: 'USD',
        billingCycle: BillingCycle.MONTHLY,
        category: Category.OTHER,
        nextRenewalDate: new Date().toISOString().split('T')[0],
        autoPayEnabled: true
    });
    setAiInput('');
  };

  return (
    <div className="fixed inset-0 z-[100] flex items-center justify-center p-4 bg-black/60 backdrop-blur-sm">
      <div className="bg-slate-900 border border-slate-700 rounded-2xl w-full max-w-lg shadow-2xl overflow-hidden">
        
        {/* Header */}
        <div className="flex justify-between items-center p-6 border-b border-slate-800">
            <h2 className="text-xl font-bold text-white">Add Subscription</h2>
            <button onClick={onClose} className="text-slate-400 hover:text-white">
                <X className="w-6 h-6" />
            </button>
        </div>

        {/* Tabs */}
        <div className="flex border-b border-slate-800">
            <button 
                onClick={() => setActiveTab('manual')}
                className={`flex-1 py-3 text-sm font-medium transition-colors ${activeTab === 'manual' ? 'text-indigo-400 border-b-2 border-indigo-500' : 'text-slate-400 hover:text-slate-200'}`}
            >
                Manual Entry
            </button>
            <button 
                onClick={() => setActiveTab('ai')}
                className={`flex-1 py-3 text-sm font-medium transition-colors flex items-center justify-center gap-2 ${activeTab === 'ai' ? 'text-indigo-400 border-b-2 border-indigo-500' : 'text-slate-400 hover:text-slate-200'}`}
            >
                <Wand2 className="w-4 h-4" />
                Magic Import
            </button>
        </div>

        <div className="p-6">
            {activeTab === 'ai' ? (
                <div className="space-y-4">
                    <p className="text-sm text-slate-400">
                        Paste an SMS notification, bank transaction description, or email snippet. Gemini will extract the details for you.
                    </p>
                    <textarea 
                        className="w-full bg-slate-800 border border-slate-700 rounded-lg p-3 text-slate-200 focus:ring-2 focus:ring-indigo-500 focus:outline-none min-h-[150px]"
                        placeholder="e.g., You've paid $15.99 to Netflix on Jun 20 via Debit Card ending 1234..."
                        value={aiInput}
                        onChange={(e) => setAiInput(e.target.value)}
                    />
                    <button 
                        onClick={handleAiParse}
                        disabled={loading || !aiInput.trim()}
                        className="w-full bg-indigo-600 hover:bg-indigo-500 text-white font-semibold py-3 rounded-lg flex items-center justify-center gap-2 disabled:opacity-50 disabled:cursor-not-allowed"
                    >
                        {loading ? <Loader2 className="w-5 h-5 animate-spin" /> : <Wand2 className="w-5 h-5" />}
                        {loading ? 'Analyzing...' : 'Extract Details'}
                    </button>
                </div>
            ) : (
                <form onSubmit={handleSubmit} className="space-y-4">
                    <div>
                        <label className="block text-xs font-medium text-slate-400 mb-1">Service Name</label>
                        <input 
                            type="text" 
                            required
                            className="w-full bg-slate-800 border border-slate-700 rounded-lg p-2.5 text-white focus:ring-2 focus:ring-indigo-500 focus:outline-none"
                            value={formData.name || ''}
                            onChange={e => setFormData({...formData, name: e.target.value})}
                            placeholder="Netflix, Spotify, etc."
                        />
                    </div>
                    
                    <div className="grid grid-cols-2 gap-4">
                        <div>
                            <label className="block text-xs font-medium text-slate-400 mb-1">Cost</label>
                            <input 
                                type="number" 
                                required
                                step="0.01"
                                className="w-full bg-slate-800 border border-slate-700 rounded-lg p-2.5 text-white focus:ring-2 focus:ring-indigo-500 focus:outline-none"
                                value={formData.cost || ''}
                                onChange={e => setFormData({...formData, cost: parseFloat(e.target.value)})}
                            />
                        </div>
                        <div>
                            <label className="block text-xs font-medium text-slate-400 mb-1">Billing Cycle</label>
                            <select 
                                className="w-full bg-slate-800 border border-slate-700 rounded-lg p-2.5 text-white focus:ring-2 focus:ring-indigo-500 focus:outline-none"
                                value={formData.billingCycle}
                                onChange={e => setFormData({...formData, billingCycle: e.target.value as BillingCycle})}
                            >
                                {Object.values(BillingCycle).map(c => <option key={c} value={c}>{c}</option>)}
                            </select>
                        </div>
                    </div>

                    <div className="grid grid-cols-2 gap-4">
                        <div>
                             <label className="block text-xs font-medium text-slate-400 mb-1">Category</label>
                            <select 
                                className="w-full bg-slate-800 border border-slate-700 rounded-lg p-2.5 text-white focus:ring-2 focus:ring-indigo-500 focus:outline-none"
                                value={formData.category}
                                onChange={e => setFormData({...formData, category: e.target.value as Category})}
                            >
                                {Object.values(Category).map(c => <option key={c} value={c}>{c}</option>)}
                            </select>
                        </div>
                         <div>
                            <label className="block text-xs font-medium text-slate-400 mb-1">Next Renewal</label>
                            <input 
                                type="date"
                                required
                                className="w-full bg-slate-800 border border-slate-700 rounded-lg p-2.5 text-white focus:ring-2 focus:ring-indigo-500 focus:outline-none"
                                value={formData.nextRenewalDate ? new Date(formData.nextRenewalDate).toISOString().split('T')[0] : ''}
                                onChange={e => setFormData({...formData, nextRenewalDate: new Date(e.target.value).toISOString()})}
                            />
                        </div>
                    </div>

                    <div className="flex items-center gap-2 pt-2">
                        <input 
                            type="checkbox"
                            id="autopay"
                            checked={formData.autoPayEnabled}
                            onChange={e => setFormData({...formData, autoPayEnabled: e.target.checked})}
                            className="w-4 h-4 rounded border-slate-600 bg-slate-700 text-indigo-600 focus:ring-indigo-500"
                        />
                        <label htmlFor="autopay" className="text-sm text-slate-300">Auto-pay Enabled</label>
                    </div>

                    <button 
                        type="submit"
                        className="w-full bg-indigo-600 hover:bg-indigo-500 text-white font-semibold py-3 rounded-lg mt-2 flex items-center justify-center gap-2"
                    >
                        <Check className="w-5 h-5" />
                        Save Subscription
                    </button>
                </form>
            )}
        </div>

      </div>
    </div>
  );
};

import React from 'react';
import { Subscription, Category } from '../types';
import { PieChart, Pie, Cell, ResponsiveContainer, Legend, Tooltip } from 'recharts';

interface AnalyticsProps {
  subscriptions: Subscription[];
}

const COLORS = ['#6366f1', '#8b5cf6', '#ec4899', '#10b981', '#f59e0b'];

export const Analytics: React.FC<AnalyticsProps> = ({ subscriptions }) => {
  
  const categoryData = Object.values(Category).map((cat, index) => {
    const value = subscriptions
        .filter(s => s.category === cat)
        .reduce((acc, curr) => acc + curr.cost, 0);
    return { name: cat, value };
  }).filter(item => item.value > 0);

  const totalYearlyProjection = subscriptions.reduce((acc, sub) => {
     let yearly = sub.cost;
     if (sub.billingCycle === 'Monthly') yearly = sub.cost * 12;
     if (sub.billingCycle === 'Weekly') yearly = sub.cost * 52;
     return acc + yearly;
  }, 0);

  return (
    <div className="pb-20 md:pb-0">
        <header className="mb-8">
            <h2 className="text-2xl font-bold text-white mb-2">Spending Analytics</h2>
            <p className="text-slate-400">Deep dive into where your money goes.</p>
        </header>

        <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div className="bg-slate-800/50 p-6 rounded-2xl border border-slate-700/50 min-h-[400px]">
                <h3 className="text-lg font-semibold text-white mb-6">Spend by Category</h3>
                <div className="h-[300px] w-full">
                    <ResponsiveContainer width="100%" height="100%">
                        <PieChart>
                            <Pie
                                data={categoryData}
                                cx="50%"
                                cy="50%"
                                innerRadius={60}
                                outerRadius={80}
                                paddingAngle={5}
                                dataKey="value"
                            >
                                {categoryData.map((entry, index) => (
                                    <Cell key={`cell-${index}`} fill={COLORS[index % COLORS.length]} />
                                ))}
                            </Pie>
                            <Tooltip 
                                contentStyle={{ backgroundColor: '#1e293b', borderColor: '#334155', color: '#f8fafc' }}
                                itemStyle={{ color: '#f8fafc' }}
                                formatter={(value: number) => `$${value.toFixed(2)}`}
                            />
                            <Legend verticalAlign="bottom" height={36}/>
                        </PieChart>
                    </ResponsiveContainer>
                </div>
            </div>

            <div className="space-y-6">
                <div className="bg-slate-800/50 p-6 rounded-2xl border border-slate-700/50">
                    <h3 className="text-lg font-semibold text-white mb-4">Projected Yearly Cost</h3>
                    <div className="text-4xl font-bold text-white mb-2">
                        ${totalYearlyProjection.toFixed(2)}
                    </div>
                    <p className="text-sm text-slate-400">
                        This is what you will spend in a year if you keep all current subscriptions active.
                    </p>
                </div>

                <div className="bg-slate-800/50 p-6 rounded-2xl border border-slate-700/50">
                    <h3 className="text-lg font-semibold text-white mb-4">Most Expensive</h3>
                    {subscriptions.sort((a,b) => b.cost - a.cost).slice(0, 3).map((sub, i) => (
                        <div key={sub.id} className="flex justify-between items-center py-3 border-b border-slate-700 last:border-0">
                            <div className="flex items-center gap-3">
                                <span className="text-slate-500 font-mono">0{i+1}</span>
                                <span className="font-medium text-slate-200">{sub.name}</span>
                            </div>
                            <span className="font-bold text-white">${sub.cost}</span>
                        </div>
                    ))}
                </div>
            </div>
        </div>
    </div>
  );
};

import React, { useEffect, useState } from 'react';
import { Subscription } from '../types';
import { generateOptimizationTips } from '../services/geminiService';
import { TrendingUp, AlertTriangle, Sparkles, Calendar, DollarSign } from 'lucide-react';
import { BarChart, Bar, XAxis, YAxis, Tooltip, ResponsiveContainer, Cell } from 'recharts';

interface DashboardProps {
  subscriptions: Subscription[];
}

export const Dashboard: React.FC<DashboardProps> = ({ subscriptions }) => {
  const [tips, setTips] = useState<string[]>([]);
  const [isLoadingTips, setIsLoadingTips] = useState(false);

  // Calculate stats
  const totalMonthlyCost = subscriptions.reduce((acc, sub) => {
    let monthlyCost = sub.cost;
    if (sub.billingCycle === 'Yearly') monthlyCost = sub.cost / 12;
    if (sub.billingCycle === 'Weekly') monthlyCost = sub.cost * 4;
    return acc + monthlyCost;
  }, 0);

  const upcomingRenewals = subscriptions
    .filter(sub => {
      const date = new Date(sub.nextRenewalDate);
      const today = new Date();
      const diffTime = date.getTime() - today.getTime();
      const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24)); 
      return diffDays >= 0 && diffDays <= 7;
    })
    .sort((a, b) => new Date(a.nextRenewalDate).getTime() - new Date(b.nextRenewalDate).getTime());

  useEffect(() => {
    const fetchTips = async () => {
        if (subscriptions.length > 0) {
            setIsLoadingTips(true);
            const fetchedTips = await generateOptimizationTips(subscriptions);
            setTips(fetchedTips);
            setIsLoadingTips(false);
        }
    };
    fetchTips();
  }, [subscriptions]); // Only re-run if subscriptions list changes substantially

  const chartData = subscriptions.map(sub => ({
    name: sub.name,
    cost: sub.cost
  })).sort((a, b) => b.cost - a.cost).slice(0, 5);

  return (
    <div className="space-y-6 pb-20 md:pb-0">
      <header className="mb-8">
        <h1 className="text-3xl font-bold text-white mb-2">Welcome back</h1>
        <p className="text-slate-400">Here's your subscription overview for this month.</p>
      </header>

      {/* Stats Grid */}
      <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div className="bg-slate-800/50 p-6 rounded-2xl border border-slate-700/50 backdrop-blur-sm">
          <div className="flex justify-between items-start mb-4">
            <div className="p-3 bg-indigo-500/10 rounded-lg">
              <DollarSign className="w-6 h-6 text-indigo-400" />
            </div>
            <span className="text-xs font-medium text-emerald-400 bg-emerald-400/10 px-2 py-1 rounded-full">+2.5%</span>
          </div>
          <p className="text-slate-400 text-sm mb-1">Total Monthly Cost</p>
          <h3 className="text-3xl font-bold text-white">${totalMonthlyCost.toFixed(2)}</h3>
        </div>

        <div className="bg-slate-800/50 p-6 rounded-2xl border border-slate-700/50 backdrop-blur-sm">
          <div className="flex justify-between items-start mb-4">
            <div className="p-3 bg-rose-500/10 rounded-lg">
              <Calendar className="w-6 h-6 text-rose-400" />
            </div>
            <span className="text-xs font-medium text-slate-400 bg-slate-700 px-2 py-1 rounded-full">{upcomingRenewals.length} Pending</span>
          </div>
          <p className="text-slate-400 text-sm mb-1">Upcoming Renewals (7d)</p>
          <h3 className="text-3xl font-bold text-white">
            {upcomingRenewals.length > 0 ? upcomingRenewals[0].name : 'None'}
          </h3>
           {upcomingRenewals.length > 0 && (
              <p className="text-xs text-rose-400 mt-1">Due {new Date(upcomingRenewals[0].nextRenewalDate).toLocaleDateString()}</p>
           )}
        </div>

        <div className="bg-slate-800/50 p-6 rounded-2xl border border-slate-700/50 backdrop-blur-sm">
           <div className="flex justify-between items-start mb-4">
            <div className="p-3 bg-amber-500/10 rounded-lg">
              <TrendingUp className="w-6 h-6 text-amber-400" />
            </div>
            <span className="text-xs font-medium text-slate-400 bg-slate-700 px-2 py-1 rounded-full">{subscriptions.length} Active</span>
          </div>
          <p className="text-slate-400 text-sm mb-1">Active Subscriptions</p>
          <h3 className="text-3xl font-bold text-white">{subscriptions.length}</h3>
        </div>
      </div>

      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        {/* Chart Section */}
        <div className="bg-slate-800/50 p-6 rounded-2xl border border-slate-700/50">
          <h3 className="text-lg font-semibold text-white mb-6 flex items-center gap-2">
            <TrendingUp className="w-5 h-5 text-indigo-400" />
            Top Spenders
          </h3>
          <div className="h-64 w-full">
            <ResponsiveContainer width="100%" height="100%">
              <BarChart data={chartData}>
                <XAxis dataKey="name" stroke="#94a3b8" fontSize={12} tickLine={false} axisLine={false} />
                <YAxis stroke="#94a3b8" fontSize={12} tickLine={false} axisLine={false} tickFormatter={(value) => `$${value}`} />
                <Tooltip 
                  cursor={{fill: 'rgba(255,255,255,0.05)'}}
                  contentStyle={{ backgroundColor: '#1e293b', borderColor: '#334155', color: '#f8fafc' }}
                />
                <Bar dataKey="cost" radius={[4, 4, 0, 0]}>
                  {chartData.map((entry, index) => (
                    <Cell key={`cell-${index}`} fill={index % 2 === 0 ? '#6366f1' : '#818cf8'} />
                  ))}
                </Bar>
              </BarChart>
            </ResponsiveContainer>
          </div>
        </div>

        {/* AI Insights Section */}
        <div className="bg-gradient-to-br from-indigo-900/50 to-slate-800/50 p-6 rounded-2xl border border-indigo-500/20 relative overflow-hidden">
          <div className="absolute top-0 right-0 p-32 bg-indigo-500/10 rounded-full blur-3xl -translate-y-1/2 translate-x-1/2 pointer-events-none"></div>
          
          <div className="flex items-center gap-2 mb-4">
             <Sparkles className="w-5 h-5 text-yellow-400" />
             <h3 className="text-lg font-semibold text-white">Gemini Insights</h3>
          </div>

          {isLoadingTips ? (
            <div className="space-y-3 animate-pulse">
                <div className="h-4 bg-slate-700 rounded w-3/4"></div>
                <div className="h-4 bg-slate-700 rounded w-1/2"></div>
                <div className="h-4 bg-slate-700 rounded w-5/6"></div>
            </div>
          ) : (
            <div className="space-y-4">
               {tips.length > 0 ? (
                  tips.map((tip, idx) => (
                    <div key={idx} className="flex gap-3 items-start bg-slate-900/40 p-3 rounded-lg border border-slate-700/50">
                        <AlertTriangle className="w-4 h-4 text-amber-400 shrink-0 mt-1" />
                        <p className="text-sm text-slate-300 leading-relaxed">{tip}</p>
                    </div>
                  ))
               ) : (
                 <p className="text-slate-400 italic">No specific optimization tips found for current subscriptions.</p>
               )}
            </div>
          )}
        </div>
      </div>
    </div>
  );
};

import React from 'react';
import { CreditCard, PieChart, Users, PlusCircle, LayoutDashboard } from 'lucide-react';

interface LayoutProps {
  children: React.ReactNode;
  activeTab: string;
  setActiveTab: (tab: string) => void;
  onAddClick: () => void;
}

export const Layout: React.FC<LayoutProps> = ({ children, activeTab, setActiveTab, onAddClick }) => {
  const navItems = [
    { id: 'dashboard', icon: LayoutDashboard, label: 'Dashboard' },
    { id: 'subscriptions', icon: CreditCard, label: 'Subscriptions' },
    { id: 'analytics', icon: PieChart, label: 'Analytics' },
    { id: 'sharing', icon: Users, label: 'Sharing Hub' },
  ];

  return (
    <div className="min-h-screen bg-slate-900 text-slate-100 flex flex-col md:flex-row">
      {/* Sidebar Desktop */}
      <aside className="hidden md:flex flex-col w-64 border-r border-slate-800 bg-slate-900/50 backdrop-blur-xl h-screen sticky top-0">
        <div className="p-6">
          <div className="flex items-center gap-2 text-indigo-500 font-bold text-2xl">
            <CreditCard className="w-8 h-8" />
            <span>SubTracker</span>
          </div>
        </div>
        
        <nav className="flex-1 px-4 space-y-2">
          {navItems.map((item) => (
            <button
              key={item.id}
              onClick={() => setActiveTab(item.id)}
              className={`w-full flex items-center gap-3 px-4 py-3 rounded-xl transition-all duration-200 ${
                activeTab === item.id
                  ? 'bg-indigo-600 text-white shadow-lg shadow-indigo-900/20'
                  : 'text-slate-400 hover:bg-slate-800 hover:text-slate-200'
              }`}
            >
              <item.icon className="w-5 h-5" />
              <span className="font-medium">{item.label}</span>
            </button>
          ))}
        </nav>

        <div className="p-4 border-t border-slate-800">
          <button
            onClick={onAddClick}
            className="w-full flex items-center justify-center gap-2 bg-gradient-to-r from-indigo-500 to-purple-600 hover:from-indigo-400 hover:to-purple-500 text-white py-3 rounded-xl font-semibold shadow-lg transition-all"
          >
            <PlusCircle className="w-5 h-5" />
            <span>Add New</span>
          </button>
        </div>
      </aside>

      {/* Mobile Header */}
      <div className="md:hidden bg-slate-900 border-b border-slate-800 p-4 sticky top-0 z-50 flex justify-between items-center">
        <div className="flex items-center gap-2 text-indigo-500 font-bold text-xl">
          <CreditCard className="w-6 h-6" />
          <span>SubTracker</span>
        </div>
        <button onClick={onAddClick} className="text-indigo-400">
           <PlusCircle className="w-6 h-6" />
        </button>
      </div>

      {/* Main Content */}
      <main className="flex-1 overflow-y-auto p-4 md:p-8 relative">
        <div className="max-w-7xl mx-auto">
          {children}
        </div>
      </main>

      {/* Mobile Bottom Nav */}
      <div className="md:hidden fixed bottom-0 left-0 right-0 bg-slate-900 border-t border-slate-800 flex justify-around p-3 z-50">
        {navItems.map((item) => (
            <button
              key={item.id}
              onClick={() => setActiveTab(item.id)}
              className={`flex flex-col items-center gap-1 ${
                activeTab === item.id ? 'text-indigo-500' : 'text-slate-500'
              }`}
            >
              <item.icon className="w-5 h-5" />
              <span className="text-xs">{item.label}</span>
            </button>
          ))}
      </div>
    </div>
  );
};

import React, { useState } from 'react';
import { Subscription } from '../types';
import { Users, ArrowRight, Share2 } from 'lucide-react';

interface SharingHubProps {
  subscriptions: Subscription[];
}

export const SharingHub: React.FC<SharingHubProps> = ({ subscriptions }) => {
  const [selectedSubId, setSelectedSubId] = useState<string>(subscriptions[0]?.id || '');
  const [peopleCount, setPeopleCount] = useState<number>(2);

  const selectedSub = subscriptions.find(s => s.id === selectedSubId);

  const calculateSplit = () => {
    if (!selectedSub) return 0;
    return selectedSub.cost / peopleCount;
  };

  const savings = selectedSub ? selectedSub.cost - calculateSplit() : 0;

  return (
    <div className="pb-20 md:pb-0">
      <header className="mb-8">
        <h2 className="text-2xl font-bold text-white mb-2 flex items-center gap-3">
            <Users className="w-8 h-8 text-indigo-500" />
            Subscription Splitting
        </h2>
        <p className="text-slate-400">Calculate how much you save by sharing family plans with friends.</p>
      </header>

      <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
        {/* Calculator */}
        <div className="bg-slate-800/50 p-6 rounded-2xl border border-slate-700/50">
            <h3 className="text-lg font-semibold text-white mb-6">Split Calculator</h3>
            
            <div className="space-y-6">
                <div>
                    <label className="block text-sm font-medium text-slate-400 mb-2">Select Service</label>
                    <select 
                        className="w-full bg-slate-900 border border-slate-700 rounded-lg p-3 text-white focus:ring-2 focus:ring-indigo-500 focus:outline-none"
                        value={selectedSubId}
                        onChange={(e) => setSelectedSubId(e.target.value)}
                    >
                        {subscriptions.map(s => (
                            <option key={s.id} value={s.id}>{s.name} (${s.cost})</option>
                        ))}
                    </select>
                </div>

                <div>
                    <label className="block text-sm font-medium text-slate-400 mb-2">Number of People</label>
                    <div className="flex items-center gap-4">
                        <input 
                            type="range" 
                            min="2" 
                            max="6" 
                            step="1"
                            value={peopleCount}
                            onChange={(e) => setPeopleCount(parseInt(e.target.value))}
                            className="w-full h-2 bg-slate-700 rounded-lg appearance-none cursor-pointer accent-indigo-500"
                        />
                        <span className="text-xl font-bold text-white min-w-[2rem] text-center">{peopleCount}</span>
                    </div>
                    <div className="flex justify-between text-xs text-slate-500 mt-2 px-1">
                        <span>2 People</span>
                        <span>6 People</span>
                    </div>
                </div>

                <div className="pt-6 border-t border-slate-700">
                    <div className="flex justify-between items-center mb-2">
                        <span className="text-slate-400">Cost per person</span>
                        <span className="text-2xl font-bold text-indigo-400">
                            ${calculateSplit().toFixed(2)}
                        </span>
                    </div>
                     <div className="flex justify-between items-center bg-emerald-500/10 p-3 rounded-lg border border-emerald-500/20">
                        <span className="text-emerald-400 font-medium">You Save</span>
                        <span className="text-lg font-bold text-emerald-400">
                            ${savings.toFixed(2)}
                            <span className="text-xs font-normal opacity-70 ml-1">/{selectedSub?.billingCycle === 'Monthly' ? 'mo' : 'yr'}</span>
                        </span>
                    </div>
                </div>
            </div>
        </div>

        {/* Action / Invite */}
        <div className="bg-gradient-to-br from-indigo-900 to-slate-900 p-8 rounded-2xl border border-indigo-500/30 flex flex-col justify-center items-center text-center">
            <div className="p-4 bg-indigo-500 rounded-full mb-6 shadow-lg shadow-indigo-500/30">
                <Share2 className="w-8 h-8 text-white" />
            </div>
            <h3 className="text-xl font-bold text-white mb-3">Invite Friends</h3>
            <p className="text-slate-300 mb-6 max-w-xs">
                Send a pre-filled message to your friends to organize the payment split for {selectedSub?.name}.
            </p>
            <button className="bg-white text-indigo-900 hover:bg-indigo-50 font-bold py-3 px-6 rounded-xl flex items-center gap-2 transition-colors">
                Share Payment Link <ArrowRight className="w-4 h-4" />
            </button>
        </div>
      </div>
    </div>
  );
};

import React from 'react';
import { Subscription, Category } from '../types';
import { Trash2, ExternalLink, Zap } from 'lucide-react';

interface SubscriptionListProps {
  subscriptions: Subscription[];
  onDelete: (id: string) => void;
}

const categoryColors: Record<string, string> = {
  [Category.ENTERTAINMENT]: 'bg-purple-500/20 text-purple-300 border-purple-500/30',
  [Category.UTILITIES]: 'bg-blue-500/20 text-blue-300 border-blue-500/30',
  [Category.SOFTWARE]: 'bg-cyan-500/20 text-cyan-300 border-cyan-500/30',
  [Category.FITNESS]: 'bg-emerald-500/20 text-emerald-300 border-emerald-500/30',
  [Category.OTHER]: 'bg-slate-500/20 text-slate-300 border-slate-500/30',
};

export const SubscriptionList: React.FC<SubscriptionListProps> = ({ subscriptions, onDelete }) => {
  return (
    <div className="pb-20 md:pb-0">
      <div className="flex justify-between items-center mb-6">
        <h2 className="text-2xl font-bold text-white">Your Subscriptions</h2>
        <div className="text-sm text-slate-400">
           Total: {subscriptions.length}
        </div>
      </div>

      <div className="grid gap-4">
        {subscriptions.map((sub) => {
            const nextPayment = new Date(sub.nextRenewalDate);
            const isSoon = (nextPayment.getTime() - new Date().getTime()) < (7 * 24 * 60 * 60 * 1000);

            return (
            <div key={sub.id} className="group bg-slate-800/40 hover:bg-slate-800/60 border border-slate-700/50 rounded-xl p-4 transition-all duration-200 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
                <div className="flex items-center gap-4">
                    <div className="w-12 h-12 rounded-full bg-slate-700 flex items-center justify-center text-xl font-bold text-indigo-400 uppercase">
                        {sub.name.substring(0, 2)}
                    </div>
                    <div>
                        <h3 className="font-semibold text-lg text-white flex items-center gap-2">
                            {sub.name}
                            {sub.autoPayEnabled && <Zap className="w-3 h-3 text-yellow-400" fill="currentColor" />}
                        </h3>
                        <div className="flex items-center gap-2 mt-1">
                            <span className={`text-xs px-2 py-0.5 rounded-full border ${categoryColors[sub.category] || categoryColors.Other}`}>
                                {sub.category}
                            </span>
                            <span className="text-xs text-slate-400">
                                {sub.billingCycle}
                            </span>
                        </div>
                    </div>
                </div>

                <div className="flex items-center justify-between w-full sm:w-auto sm:justify-end gap-6">
                    <div className="text-right">
                        <div className="font-bold text-white text-lg">
                            {sub.currency === 'USD' ? '$' : sub.currency} {sub.cost}
                        </div>
                        <div className={`text-xs ${isSoon ? 'text-rose-400 font-medium' : 'text-slate-500'}`}>
                            Next: {nextPayment.toLocaleDateString()}
                        </div>
                    </div>
                    
                    <div className="flex gap-2 opacity-0 group-hover:opacity-100 transition-opacity">
                         <button 
                            onClick={() => onDelete(sub.id)}
                            className="p-2 hover:bg-rose-500/20 rounded-lg text-slate-400 hover:text-rose-400 transition-colors"
                            title="Remove Subscription"
                        >
                            <Trash2 className="w-5 h-5" />
                        </button>
                    </div>
                </div>
            </div>
            );
        })}
        {subscriptions.length === 0 && (
            <div className="text-center py-20 text-slate-500">
                <p>No subscriptions found. Add one to get started!</p>
            </div>
        )}
      </div>
    </div>
  );
};

import { BillingCycle, Category, Subscription } from "./types";

export const INITIAL_SUBSCRIPTIONS: Subscription[] = [
  {
    id: '1',
    name: 'Netflix Premium',
    cost: 19.99,
    currency: 'USD',
    billingCycle: BillingCycle.MONTHLY,
    nextRenewalDate: new Date(Date.now() + 5 * 24 * 60 * 60 * 1000).toISOString(), // 5 days from now
    category: Category.ENTERTAINMENT,
    autoPayEnabled: true
  },
  {
    id: '2',
    name: 'Spotify Duo',
    cost: 12.99,
    currency: 'USD',
    billingCycle: BillingCycle.MONTHLY,
    nextRenewalDate: new Date(Date.now() + 15 * 24 * 60 * 60 * 1000).toISOString(),
    category: Category.ENTERTAINMENT,
    autoPayEnabled: true
  },
  {
    id: '3',
    name: 'AWS Route53',
    cost: 12.00,
    currency: 'USD',
    billingCycle: BillingCycle.YEARLY,
    nextRenewalDate: new Date(Date.now() + 200 * 24 * 60 * 60 * 1000).toISOString(),
    category: Category.SOFTWARE,
    autoPayEnabled: true
  },
  {
    id: '4',
    name: 'Gym Membership',
    cost: 45.00,
    currency: 'USD',
    billingCycle: BillingCycle.MONTHLY,
    nextRenewalDate: new Date(Date.now() + 2 * 24 * 60 * 60 * 1000).toISOString(),
    category: Category.FITNESS,
    autoPayEnabled: false
  },
  {
    id: '5',
    name: 'Adobe Creative Cloud',
    cost: 54.99,
    currency: 'USD',
    billingCycle: BillingCycle.MONTHLY,
    nextRenewalDate: new Date(Date.now() + 28 * 24 * 60 * 60 * 1000).toISOString(),
    category: Category.SOFTWARE,
    autoPayEnabled: true
  }
];

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>SubTracker AI</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
      body {
        font-family: 'Inter', sans-serif;
        background-color: #0f172a; /* Slate 900 */
        color: #f8fafc; /* Slate 50 */
      }
      /* Custom scrollbar for webkit */
      ::-webkit-scrollbar {
        width: 8px;
      }
      ::-webkit-scrollbar-track {
        background: #1e293b; 
      }
      ::-webkit-scrollbar-thumb {
        background: #475569; 
        border-radius: 4px;
      }
      ::-webkit-scrollbar-thumb:hover {
        background: #64748b; 
      }
    </style>
  <script type="importmap">
{
  "imports": {
    "lucide-react": "https://esm.sh/lucide-react@^0.562.0",
    "react/": "https://esm.sh/react@^19.2.3/",
    "react": "https://esm.sh/react@^19.2.3",
    "recharts": "https://esm.sh/recharts@^3.6.0",
    "react-dom/": "https://esm.sh/react-dom@^19.2.3/",
    "@google/genai": "https://esm.sh/@google/genai@^1.35.0"
  }
}
</script>
</head>
  <body>
    <div id="root"></div>
  </body>
</html>

import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

const rootElement = document.getElementById('root');
if (!rootElement) {
  throw new Error("Could not find root element to mount to");
}

const root = ReactDOM.createRoot(rootElement);
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
{
  "name": "Copy of SubTracker AI",
  "description": "A smart subscription tracking dashboard that analyzes spending, suggests optimizations via Gemini AI, and facilitates subscription splitting.",
  "requestFramePermissions": []
}
import { GoogleGenAI, Type } from "@google/genai";
import { BillingCycle, Category, Subscription } from "../types";

const apiKey = process.env.API_KEY || '';
const ai = new GoogleGenAI({ apiKey });

export const parseSubscriptionFromText = async (text: string): Promise<Partial<Subscription> | null> => {
  if (!apiKey) {
    console.error("API Key missing");
    return null;
  }

  try {
    const response = await ai.models.generateContent({
      model: "gemini-3-flash-preview",
      contents: `Extract subscription details from the following text (SMS, bank transaction, or email). 
      If a field is missing, make a reasonable guess or leave null. 
      Today's date is ${new Date().toISOString()}.
      
      Text to analyze: "${text}"`,
      config: {
        responseMimeType: "application/json",
        responseSchema: {
          type: Type.OBJECT,
          properties: {
            name: { type: Type.STRING, description: "Name of the service (e.g., Netflix, AWS)" },
            cost: { type: Type.NUMBER, description: "Cost amount" },
            currency: { type: Type.STRING, description: "Currency code (USD, INR, EUR)" },
            billingCycle: { type: Type.STRING, enum: ["Monthly", "Yearly", "Weekly"] },
            nextRenewalDate: { type: Type.STRING, description: "ISO Date string for the next expected payment" },
            category: { type: Type.STRING, enum: ["Entertainment", "Utilities", "Software", "Fitness", "Other"] }
          },
          required: ["name", "cost", "category"]
        }
      }
    });

    if (response.text) {
      return JSON.parse(response.text) as Partial<Subscription>;
    }
    return null;
  } catch (error) {
    console.error("Error parsing subscription text:", error);
    return null;
  }
};

export const generateOptimizationTips = async (subscriptions: Subscription[]): Promise<string[]> => {
  if (!apiKey || subscriptions.length === 0) return [];

  try {
    const subSummary = subscriptions.map(s => `${s.name}: ${s.currency}${s.cost}/${s.billingCycle}`).join(', ');

    const response = await ai.models.generateContent({
      model: "gemini-3-flash-preview",
      contents: `Analyze these subscriptions: [${subSummary}]. 
      Provide 3 short, actionable tips to save money (e.g., family plans, annual billing discounts, cancelling overlaps). 
      Return valid JSON array of strings.`,
      config: {
        responseMimeType: "application/json",
        responseSchema: {
          type: Type.ARRAY,
          items: { type: Type.STRING }
        }
      }
    });

    if (response.text) {
      return JSON.parse(response.text);
    }
    return [];
  } catch (error) {
    console.error("Error generating tips:", error);
    return [];
  }
};
export enum BillingCycle {
  MONTHLY = 'Monthly',
  YEARLY = 'Yearly',
  WEEKLY = 'Weekly'
}

export enum Category {
  ENTERTAINMENT = 'Entertainment',
  UTILITIES = 'Utilities',
  SOFTWARE = 'Software',
  FITNESS = 'Fitness',
  OTHER = 'Other'
}

export interface Subscription {
  id: string;
  name: string;
  cost: number;
  currency: string;
  billingCycle: BillingCycle;
  nextRenewalDate: string; // ISO Date string
  category: Category;
  description?: string;
  autoPayEnabled: boolean;
  sharedWith?: number; // Number of people sharing
}

export interface SpendingInsight {
  title: string;
  description: string;
  type: 'warning' | 'suggestion' | 'good';
}

export interface ChartDataPoint {
  name: string;
  value: number;
}
