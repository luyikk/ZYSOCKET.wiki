4.3 ZYNetRingBufferPoolV2 有严重BUG。请重新下载 ZYNetRingBufferPoolV2 或者。 自行修改 为

        public override bool Read(out byte[] data)
        {
            int count = GetHeadLengt();

            if (count < 0)
            {
                data = null;
                return false;
            }


            if (count == 0)
            {
                data = null;
                return false;
            }

            if (count > MAXSIZE)
            {
                Flush();
                data = null;
                return false;
            }

            if (count > _length)
            {
                data = null;
                return false;
            }

            _current += 1;

            if(Length>0)
                Length -= 1;

            data = Read(count);

            return true;
        }