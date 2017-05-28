<pre>
    import android.app.Activity;
    import android.os.Bundle;
    import android.support.v7.widget.LinearLayoutManager;
    import android.support.v7.widget.RecyclerView;
    import android.util.Log;
    import android.view.Gravity;
    import android.view.View;
    import android.view.ViewGroup;
    import android.widget.ImageView;
    import android.widget.LinearLayout;
    import android.widget.TextView;

    import java.util.List;
    import java.util.ArrayList;

    public class NamLysSrnCls extends Activity
    {
        int LysItmHytVal = 100;

        @Override
        protected void onCreate(Bundle savedInstanceState)
        {
            super.onCreate(savedInstanceState);
            RecyclerView NamLysLyoVav = new RecyclerView(this);

            NamLysAdrCls NamLysAdrVar = new NamLysAdrCls(GetItmAryLysFnc());
            NamLysLyoVav.setAdapter(NamLysAdrVar);
            NamLysLyoVav.setLayoutManager(new LinearLayoutManager(this));

            setContentView(NamLysLyoVav);
        }

    // |=> Assign Lys Items.
        List<ItmLysCls> GetItmAryLysFnc()
        {
            List<ItmLysCls> ItmAryLysVar = new ArrayList<>();
            String[] LysTtlAryVar = {"ItmTtl1", "ItmTtl2", "ItmTtl3", "ItmTtl4", "ItmTtl5"};
            for (int i = 0; i < LysTtlAryVar.length; i++)
            {
                ItmLysCls LysItmVar = new ItmLysCls();
                LysItmVar.LysTtlVar = LysTtlAryVar[i];
                ItmAryLysVar.add(LysItmVar);
            }
            return ItmAryLysVar;
        }

        class ItmLysCls
        {
            int LysIknVar;
            String LysTtlVar;
        }

        class NamLysAdrCls extends RecyclerView.Adapter<VyuHlrCls>
        {
            List<ItmLysCls> NamAryLysVar = new ArrayList<ItmLysCls>();

            NamLysAdrCls(List<ItmLysCls> NamLysPsgVar)
            {
                this.NamAryLysVar = NamLysPsgVar;
            }

            @Override
            public VyuHlrCls onCreateViewHolder(ViewGroup HubVyuGrp, int viewType)
            {
    // |=> CodTdo Design Itm Idx Lyo
                LinearLayout NamLysItmLloVav = new LinearLayout(NamLysSrnCls.this);
                NamLysItmLloVav.setLayoutParams(new LinearLayout.LayoutParams(LinearLayout.LayoutParams.MATCH_PARENT, LysItmHytVal));

                ImageView LysImjVyuVav = new ImageView(NamLysSrnCls.this);
                LysImjVyuVav.setImageResource(R.drawable.nam_drw_imj_uic);
                LinearLayout.LayoutParams LysImjVyuRulVaj = new LinearLayout.LayoutParams(LinearLayout.LayoutParams.WRAP_CONTENT, LinearLayout.LayoutParams.WRAP_CONTENT);
                LysImjVyuRulVaj.setMarginStart(16);
                LysImjVyuRulVaj.setMarginEnd(16);
                LysImjVyuVav.setLayoutParams(LysImjVyuRulVaj);
                NamLysItmLloVav.addView(LysImjVyuVav);

                TextView  LysTxtVyuVav = new TextView(NamLysSrnCls.this);
                LysTxtVyuVav.setGravity(Gravity.CENTER_VERTICAL);
                LysTxtVyuVav.setTextSize(20);
                LinearLayout.LayoutParams LysTxtVyuRulVaj = new LinearLayout.LayoutParams(LinearLayout.LayoutParams.WRAP_CONTENT, LinearLayout.LayoutParams.WRAP_CONTENT);
                LysImjVyuRulVaj.setMarginStart(16);
                LysTxtVyuVav.setLayoutParams(LysImjVyuRulVaj);
                NamLysItmLloVav.addView(LysTxtVyuVav);

                VyuHlrCls VyuHlrVar = new VyuHlrCls(NamLysItmLloVav);
                return VyuHlrVar;
            }

            @Override
            public void onBindViewHolder(VyuHlrCls VyuHlrPsgVar, int ItmIdxPsgVar)
            {
                ItmLysCls IdxLysDtaVar = NamAryLysVar.get(ItmIdxPsgVar);
                VyuHlrPsgVar.NamLysItmLloVav.setTag(ItmIdxPsgVar);
                VyuHlrPsgVar.LysTxtVyuVav.setText(IdxLysDtaVar.LysTtlVar);
            }

            @Override
            public int getItemCount()
            {
                return NamAryLysVar.size();
            }

            void EquItmFnc(ItmLysCls EquSrgPsgVal, int IdxPsgVal)
            {
                NamAryLysVar.add(IdxPsgVal, EquSrgPsgVal);
                notifyItemInserted(IdxPsgVal);
            }

            void DquItmFnc(int IdxPsgVal)
            {
                if (IdxPsgVal < getItemCount())
                {
                    NamAryLysVar.remove(IdxPsgVal);
                    notifyItemRemoved(IdxPsgVal);
                }
            }
        }

        class VyuHlrCls extends RecyclerView.ViewHolder implements View.OnClickListener
        {
            LinearLayout NamLysItmLloVav;
            ImageView LysImjVyuVav;
            TextView LysTxtVyuVav;

            VyuHlrCls(View ItmVyuPsgVar)
            {
                super(ItmVyuPsgVar);
                NamLysItmLloVav = (LinearLayout)ItmVyuPsgVar;
                LysImjVyuVav = (ImageView) NamLysItmLloVav.getChildAt(0);
                LysTxtVyuVav = (TextView) NamLysItmLloVav.getChildAt(1);

                ItmVyuPsgVar.setOnClickListener(this);
            }

            @Override
            public void onClick(View VyuPsgVar)
            {
                int ItmIdxVal = (int)VyuPsgVar.getTag();
                Log.d("TAG", "onClick: " + ItmIdxVal);

    // |=> CodTdo On Item Selected
            }
        }
    }

</pre>    