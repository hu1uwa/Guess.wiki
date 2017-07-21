哈哈
for i in range(0, len(table)):
            if(table[i][0]=='setup' or table[i][0]=='teardown')
                self.writeservice(table[i])


            if (table[i][0] == '功能测试'):
                for j in range(i, len(table)):
                    if (table[j][0] != '' and i != j):
                        i = j
                        break
                    if (table[j][4] != 'setup' and table[j][4] != 'teardown'):
                        self.writeservicesuite(table[i],table[j])


0992A866D95858D961D43554023D            

AD1D094D959262D46F3CD89C6367   